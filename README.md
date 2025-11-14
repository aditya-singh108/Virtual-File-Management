# Virtual-File-Management
A Java-based Virtual File System with a multi-window GUI built using Swing. Supports creating, editing, deleting, searching, and loading files, with complete history logging. Designed using OOP and Java File I/O for an interactive file-management experience.

Code of project:-
/*  
 VirtualFileSystemMultiWindow.java  
 Multi-window version: each operation opens in its own JFrame (List, Editor, Create, Search, History).  
 Shared VFSManager instance is passed to each window.  
*/

import javax.swing.*;
import javax.swing.border.EmptyBorder;
import java.awt.*;
import java.awt.event.*;
import java.io.*;
import java.nio.charset.StandardCharsets;
import java.nio.file.*;
import java.text.SimpleDateFormat;
import java.util.*;
import java.util.List;

// ----- Main entry -----
public class VirtualFileSystemMultiWindow {
    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            try {
                VFSManager manager = new VFSManager();
                new LauncherWindow(manager).setVisible(true);
            } catch (IOException e) {
                e.printStackTrace();
                JOptionPane.showMessageDialog(null, "Failed to initialize VFS manager: " + e.getMessage());
            }
        });
    }
}

// ----- Domain classes (same as single-window version) -----
class VirtualFile {
    private String name;
    private String content;
    private File diskFile;

    public VirtualFile(String name, String content, File diskFile) {
        this.name = name;
        this.content = content;
        this.diskFile = diskFile;
    }

    public String getName() { return name; }
    public String getContent() { return content; }
    public void setContent(String content) { this.content = content; }
    public File getDiskFile() { return diskFile; }
}

class HistoryEntry {
    public final Date timestamp;
    public final String action;
    public final String note;

    public HistoryEntry(Date timestamp, String action, String note) {
        this.timestamp = timestamp;
        this.action = action;
        this.note = note;
    }

    @Override
    public String toString() {
        return new SimpleDateFormat("yyyy-MM-dd HH:mm:ss").format(timestamp)
                + " - " + action + " - " + note;
    }
}

class VFSManager {
    private final Path baseDir;
    private final Path historyDir;

    public VFSManager() throws IOException {
        baseDir = Paths.get(System.getProperty("user.dir"), "vfs_files");
        historyDir = baseDir.resolve(".history");

        if (!Files.exists(baseDir)) Files.createDirectories(baseDir);
        if (!Files.exists(historyDir)) Files.createDirectories(historyDir);
    }

    public List<VirtualFile> listFiles() throws IOException {
        List<VirtualFile> list = new ArrayList<>();
        try (DirectoryStream<Path> ds = Files.newDirectoryStream(baseDir)) {
            for (Path p : ds) {
                if (Files.isDirectory(p)) continue;
                if (p.getFileName().toString().equals(".history")) continue;

                String content = readFile(p.toFile());
                list.add(new VirtualFile(p.getFileName().toString(), content, p.toFile()));
            }
        }
        return list;
    }

    public VirtualFile createFile(String filename, String content) throws IOException {
        Path target = baseDir.resolve(filename);
        if (Files.exists(target))
            throw new IOException("File already exists: " + filename);

        Files.write(target, content.getBytes(StandardCharsets.UTF_8),
                StandardOpenOption.CREATE_NEW);

        appendHistory(filename, new HistoryEntry(new Date(), "CREATED", "Initial create"));
        return new VirtualFile(filename, content, target.toFile());
    }

    public void saveFile(VirtualFile vf) throws IOException {
        Path target = baseDir.resolve(vf.getName());
        Files.write(target, vf.getContent().getBytes(StandardCharsets.UTF_8),
                StandardOpenOption.CREATE, StandardOpenOption.TRUNCATE_EXISTING);

        appendHistory(vf.getName(),
                new HistoryEntry(new Date(), "SAVED",
                        "Saved content, length=" + vf.getContent().length()));
    }

    public void deleteFile(VirtualFile vf) throws IOException {
        Path target = baseDir.resolve(vf.getName());
        if (Files.exists(target)) Files.delete(target);

        appendHistory(vf.getName(),
                new HistoryEntry(new Date(), "DELETED", "Deleted file"));
    }

    public void appendHistory(String filename, HistoryEntry entry) throws IOException {
        Path h = historyDir.resolve(filename + ".history");
        String line = entry.toString() + System.lineSeparator();
        Files.write(h, line.getBytes(StandardCharsets.UTF_8),
                StandardOpenOption.CREATE, StandardOpenOption.APPEND);
    }

    public List<HistoryEntry> readHistory(String filename) throws IOException {
        List<HistoryEntry> out = new ArrayList<>();
        Path h = historyDir.resolve(filename + ".history");

        if (!Files.exists(h)) return out;

        List<String> lines = Files.readAllLines(h, StandardCharsets.UTF_8);
        for (String line : lines) {
            String[] parts = line.split(" - ", 3);
            try {
                Date d = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss").parse(parts[0]);
                out.add(new HistoryEntry(d, parts[1], parts.length > 2 ? parts[2] : ""));
            } catch (Exception ignored) {}
        }
        return out;
    }

    public static String readFile(File f) throws IOException {
        byte[] b = Files.readAllBytes(f.toPath());
        return new String(b, StandardCharsets.UTF_8);
    }

    public List<VirtualFile> searchByName(String query) throws IOException {
        List<VirtualFile> matches = new ArrayList<>();
        for (VirtualFile vf : listFiles()) {
            if (vf.getName().toLowerCase().contains(query.toLowerCase()))
                matches.add(vf);
        }
        return matches;
    }

    public List<VirtualFile> searchInContent(String query) throws IOException {
        List<VirtualFile> matches = new ArrayList<>();
        for (VirtualFile vf : listFiles()) {
            if (vf.getContent().toLowerCase().contains(query.toLowerCase()))
                matches.add(vf);
        }
        return matches;
    }

    public VirtualFile loadExternalFile(File f) throws IOException {
        if (!f.exists()) throw new FileNotFoundException();

        String content = readFile(f);
        return new VirtualFile(f.getName(), content, f);
    }
}

// ----- Launcher Window -----
class LauncherWindow extends JFrame {
    private final VFSManager manager;

    public LauncherWindow(VFSManager manager) {
        super("VFS Launcher");
        this.manager = manager;

        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setSize(420, 220);
        setLocationRelativeTo(null);

        JPanel root = new JPanel(new BorderLayout(8, 8));
        root.setBorder(new EmptyBorder(12, 12, 12, 12));
        setContentPane(root);

        JLabel header = new JLabel("<html><h2>Virtual File System - Launcher</h2></html>");
        root.add(header, BorderLayout.NORTH);

        JPanel btnPanel = new JPanel(new GridLayout(2, 3, 8, 8));
        JButton btnList = new JButton("Open File List");
        JButton btnEditor = new JButton("Open Editor");
        JButton btnCreate = new JButton("Open Create");
        JButton btnSearch = new JButton("Open Search");
        JButton btnBrowse = new JButton("Browse Disk");
        JButton btnHistory = new JButton("Open History");

        btnPanel.add(btnList);
        btnPanel.add(btnEditor);
        btnPanel.add(btnCreate);
        btnPanel.add(btnSearch);
        btnPanel.add(btnBrowse);
        btnPanel.add(btnHistory);

        root.add(btnPanel, BorderLayout.CENTER);
        JLabel tip = new JLabel("Tip: You may open multiple windows and work in parallel.");
        root.add(tip, BorderLayout.SOUTH);

        btnList.addActionListener(e -> new ListWindow(manager).setVisible(true));
        btnEditor.addActionListener(e -> new EditorWindow(manager, null).setVisible(true));
        btnCreate.addActionListener(e -> new CreateWindow(manager).setVisible(true));
        btnSearch.addActionListener(e -> new SearchWindow(manager).setVisible(true));

        btnBrowse.addActionListener(e -> {
            JFileChooser fc = new JFileChooser();
            fc.setDialogTitle("Select a file to open");

            if (fc.showOpenDialog(this) == JFileChooser.APPROVE_OPTION) {
                File f = fc.getSelectedFile();
                try {
                    VirtualFile vf = manager.loadExternalFile(f);
                    new EditorWindow(manager, vf).setVisible(true);
                } catch (IOException ex) {
                    showError(ex);
                }
            }
        });

        btnHistory.addActionListener(e -> new HistoryWindow(manager).setVisible(true));
    }

    private void showError(Exception e) {
        JOptionPane.showMessageDialog(this, "Error: " + e.getMessage());
    }
}
