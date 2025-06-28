<html>
<body>
<!--StartFragment-->
<!DOCTYPE html>
--
  | <html lang="en">
  | <head>
  | 
  | <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  | <title>Simple File Explorer Plugin Guide</title>
  | <style>
  | body {
  | font-family: "Segoe UI", sans-serif;
  | margin: 2rem;
  | background: #0f0f0f;
  | color: #dcdcdc;
  | }
  | h1, h2, h3 {
  | color: #90caf9;
  | }
  | pre, code {
  | background: #1e1e1e;
  | color: #d4d4d4;
  | font-family: Consolas, monospace;
  | border-radius: 5px;
  | }
  | pre {
  | padding: 1em;
  | overflow-x: auto;
  | border-radius: 6px;
  | }
  | code {
  | padding: 0.2em 0.4em;
  | }
  | table {
  | width: 100%;
  | border-collapse: collapse;
  | margin: 1em 0;
  | background: #131313;
  | }
  | th, td {
  | border: 1px solid #333;
  | padding: 0.6em;
  | color: #ccc;
  | text-align: left;
  | }
  | th {
  | background: #2a2a2a;
  | }
  | ul {
  | margin-left: 1.5em;
  | }
  | code.example { color: #2e78b4; }
  | a {
  | color: #80cbc4;
  | text-decoration: none;
  | }
  | a:hover {
  | text-decoration: underline;
  | }
  | </style>
  | </head>
  | <body>
  | <h1>🧩 Simple File Explorer Plugin Guide</h1>
  |  
  | <h2>📁 File Structure</h2>
  | <p>Each plugin is a <code>.py</code> file stored in the <code>plugins/</code> folder:</p>
  | <pre>Simple File Explorer/
  | ├── plugins/
  | │   ├── my_plugin.py</pre>
  |  
  | <h2>🚀 Plugin Structure</h2>
  | <p>Each plugin must define an <code>on_load(app, tools)</code> function:</p>
  | <pre><code class="example">def on_load(app, tools):
  | def on_start():
  | tools.show_noti("Plugin loaded!")
  | tools.on_event("app_start", on_start)</code></pre>
  | <ul>
  | <li><strong>app</strong>: the Tkinter root window</li>
  | <li><strong>tools</strong>: the shared PluginAPI instance</li>
  | </ul>
  | <p>After that, a plugin has virtually <strong>any</strong> possibilities—you can even build full apps inside it!</p>
  |  
  | <h2>🛠️ PluginAPI Methods</h2>
  | <table>
  | <thead>
  | <tr><th>Method</th><th>Description</th></tr>
  | </thead>
  | <tbody>
  | <tr><td><code>on_event(event, handler)</code></td><td>Register a function for a named event</td></tr>
  | <tr><td><code>trigger_event(...)</code></td><td>Manually fire an event</td></tr>
  | <tr><td><code>show_noti(message)</code></td><td>Display a notification near the mouse</td></tr>
  | <tr><td><code>run_error(message)</code></td><td>Show a modal error box</td></tr>
  | <tr><td><code>refreshlist()</code></td><td>Refresh the UI file list</td></tr>
  | <tr><td><code>get_selected_filenames()</code></td><td>Get list of selected files</td></tr>
  | <tr><td><code>delete_path(path)</code></td><td>Delete a file or folder</td></tr>
  | <tr><td><code>events()</code></td><td>List all registered events</td></tr>
  | <tr><td><code>GetCurrentPath()</code></td><td>Return current path open in the file explorer</td></tr>
  | <tr><td><code>OnKeyPress(key, handler)</code></td><td>Detects when a key is pressed. Special characters include:<br>
  | <code>Return</code>, <code>Up</code>, <code>Control-Left</code>, <code>Alt-$</code>, etc.</td></tr>
  | </tbody>
  | </table>
  |  
  | <h2>📦 Plugin Metadata (Optional)</h2>
  | <p>Add a <code>plugin_info</code> block to declare plugin details:</p>
  | <pre><code class="example">plugin_info = {
  | "name": "Reverse Theme",
  | "author": "jr",
  | "version": "1.0.0",
  | "trusted": True
  | }</code></pre>
  | <p>This appears in the Plugin Manager if present.</p>
  |  
  | <h2>🧩 Built-In Plugin Manager</h2>
  | <p>Press <code>Ctrl+P</code> to open a window listing all installed plugins, their authors, and version numbers.</p>
  |  
  | <h2>🔔 Event Names</h2>
  | <p>(Some events are experimental or reserved.)</p>
  | <table>
  | <thead><tr><th>Event Name</th><th>Description</th></tr></thead>
  | <tbody>
  | <tr><td><code>"app_start"</code></td><td>Fired when the app starts</td></tr>
  | <tr><td><code>"app_exit"</code></td><td>Before the app quits</td></tr>
  | <tr><td><code>"plugins_loaded"</code></td><td>After all plugins are loaded</td></tr>
  | <tr><td><code>"directory_changed"</code></td><td>When the current directory changes</td></tr>
  | <tr><td><code>"file_selected"</code></td><td>When user selects files</td></tr>
  | <tr><td><code>"file_deleted"</code></td><td>After a file is deleted</td></tr>
  | <tr><td><code>"file_renamed"</code></td><td>After a file is renamed</td></tr>
  | <tr><td><code>"file_created"</code></td><td>After a new file or folder is created</td></tr>
  | <tr><td><code>"file_moved"</code></td><td>After a file is moved</td></tr>
  | <tr><td><code>"before_file_delete"</code></td><td>Before deleting a file (can cancel)</td></tr>
  | <tr><td><code>"before_directory_change"</code></td><td>Before changing folders (can cancel)</td></tr>
  | <tr><td><code>"key_pressed"</code></td><td>When a key is pressed (e.g. <code>&lt;Control-p&gt;</code>)</td></tr>
  | </tbody>
  | </table>
  |  
  | <h2>⚡ Example: React to Image Selection</h2>
  | <pre><code class="example">def on_load(app, tools):
  | def handle_file_select(files):
  | for f in files:
  | if f.lower().endswith((".jpg", ".png")):
  | tools.show_noti("📸 You selected an image!")
  |  
  | tools.on_event("file_selected", handle_file_select)</code></pre>
  |  
  | <h2>⚙️ Extra Module Access</h2>
  | <p>Access pre-imported modules via <code>tools.modules["name"]</code>.<br>
  | Available: <code>os</code>, <code>shutil</code>, <code>tkinter</code>, <code>vlc</code>, <code>PIL</code>, <code>random</code></p>
  |  
  | <h2>🪟 Example: Pop-up That Says “hey”</h2>
  | <pre><code class="example">def on_load(app, tools):
  | tk = tools.modules["tkinter"]
  |  
  | def show_window():
  | win = tk.Toplevel(app)
  | win.title("Plugin Says Hi")
  | win.geometry("200x100")
  | label = tk.Label(win, text="hey", font=("Segoe UI", 12))
  | label.pack(expand=True, padx=20, pady=20)
  | win.transient(app)
  | win.grab_set()
  | win.focus_force()
  |  
  | tools.on_event("app_start", lambda: show_window())</code></pre>
  |  
  | <h2>🎭 Example: Reversing Colors</h2>
  | <pre><code class="example">def on_load(app, tools):
  | tk = tools.modules["tkinter"]
  |  
  | def reverse_colors():
  | fg = tools.context.get("fg", "#fff")
  | bg = tools.context.get("bg", "#000")
  | inverted_fg = bg
  | inverted_bg = fg
  |  
  | def invert_widget_colors(widget):
  | try:
  | widget.configure(bg=inverted_bg, fg=inverted_fg)
  | except tk.TclError:
  | pass
  | for child in widget.winfo_children():
  | invert_widget_colors(child)
  | invert_widget_colors(app)
  | tools.show_noti("🎭 Reverse theme activated!")
  |  
  | tools.OnKeyPress("<Control-Alt-r>", reverse_colors)
  | </code></pre>
  |  
  | <h2>🧪 Debugging Tips</h2>
  | <ul>
  | <li>Use <code>print()</code> to log activity</li>
  | <li>Call <code>tools.events()</code> to inspect available event hooks</li>
  | <li>Use <code>tools.run_error(...)</code> to test error dialogs</li>
  | <li>Call <code>tools.refreshlist()</code> if your plugin changes files</li>
  | </ul>
  | </body>
  | </html>

<!--EndFragment-->
</body>
</html>