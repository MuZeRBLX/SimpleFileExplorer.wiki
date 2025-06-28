🧩 Simple File Explorer Plugin Guide
====================================

📁 File Structure
-----------------

Each plugin is a `.py` file stored in the `plugins/` folder:

Simple File Explorer/
├── plugins/
│   ├── my\_plugin.py

🚀 Plugin Structure
-------------------

Each plugin must define an `on_load(app, tools)` function:

    def on_load(app, tools):
        def on_start():
            tools.show_noti("Plugin loaded!")
        tools.on_event("app_start", on_start)

*   **app**: the Tkinter root window
*   **tools**: the shared PluginAPI instance

After that, a plugin has virtually **any** possibilities—you can even build full apps inside it!

🛠️ PluginAPI Methods
---------------------

Method

Description

`on_event(event, handler)`

Register a function for a named event

`trigger_event(...)`

Manually fire an event

`show_noti(message)`

Display a notification near the mouse

`run_error(message)`

Show a modal error box

`refreshlist()`

Refresh the UI file list

`get_selected_filenames()`

Get list of selected files

`delete_path(path)`

Delete a file or folder

`events()`

List all registered events

`GetCurrentPath()`

Return current path open in the file explorer

`OnKeyPress(key, handler)`

Detects when a key is pressed. Special characters include:  
`Return`, `Up`, `Control-Left`, `Alt-$`, etc.

📦 Plugin Metadata (Optional)
-----------------------------

Add a `plugin_info` block to declare plugin details:

    plugin_info = {
        "name": "Reverse Theme",
        "author": "jr",
        "version": "1.0.0",
        "trusted": True
    }

This appears in the Plugin Manager if present.

🧩 Built-In Plugin Manager
--------------------------

Press `Ctrl+P` to open a window listing all installed plugins, their authors, and version numbers.

🔔 Event Names
--------------

(Some events are experimental or reserved.)

Event Name

Description

`"app_start"`

Fired when the app starts

`"app_exit"`

Before the app quits

`"plugins_loaded"`

After all plugins are loaded

`"directory_changed"`

When the current directory changes

`"file_selected"`

When user selects files

`"file_deleted"`

After a file is deleted

`"file_renamed"`

After a file is renamed

`"file_created"`

After a new file or folder is created

`"file_moved"`

After a file is moved

`"before_file_delete"`

Before deleting a file (can cancel)

`"before_directory_change"`

Before changing folders (can cancel)

`"key_pressed"`

When a key is pressed (e.g. `<Control-p>`)

⚡ Example: React to Image Selection
-----------------------------------

    def on_load(app, tools):
        def handle_file_select(files):
            for f in files:
                if f.lower().endswith((".jpg", ".png")):
                    tools.show_noti("📸 You selected an image!")
    
        tools.on_event("file_selected", handle_file_select)

⚙️ Extra Module Access
----------------------

Access pre-imported modules via `tools.modules["name"]`.  
Available: `os`, `shutil`, `tkinter`, `vlc`, `PIL`, `random`

🪟 Example: Pop-up That Says “hey”
----------------------------------

    def on_load(app, tools):
        tk = tools.modules["tkinter"]
    
        def show_window():
            win = tk.Toplevel(app)
            win.title("Plugin Says Hi")
            win.geometry("200x100")
            label = tk.Label(win, text="hey", font=("Segoe UI", 12))
            label.pack(expand=True, padx=20, pady=20)
            win.transient(app)
            win.grab_set()
            win.focus_force()
    
        tools.on_event("app_start", lambda: show_window())

🎭 Example: Reversing Colors
----------------------------

    def on_load(app, tools):
        tk = tools.modules["tkinter"]
    
        def reverse_colors():
            fg = tools.context.get("fg", "#fff")
            bg = tools.context.get("bg", "#000")
            inverted_fg = bg
            inverted_bg = fg
    
            def invert_widget_colors(widget):
                try:
                    widget.configure(bg=inverted_bg, fg=inverted_fg)
                except tk.TclError:
                    pass
                for child in widget.winfo_children():
                    invert_widget_colors(child)
                    invert_widget_colors(app)
            tools.show_noti("🎭 Reverse theme activated!")
    
        tools.OnKeyPress("", reverse_colors)
    

🧪 Debugging Tips
-----------------

*   Use `print()` to log activity
*   Call `tools.events()` to inspect available event hooks
*   Use `tools.run_error(...)` to test error dialogs
*   Call `tools.refreshlist()` if your plugin changes files