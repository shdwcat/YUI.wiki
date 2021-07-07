A Screen file defines a top-level chunk of UI that you can add to your game. You might have a Main Menu screen, and Options screen, an Inventory screen, etc.

For performance reasons, you will want to only have as few screens active at a time as possible, so try to put as much of your UI into a single screen as you can!

The Example Project has several screens that you can browse here:<br/>
https://github.com/shdwcat/YUI/tree/main/datafiles/YUI/Screens

## Screen File Format

A screen file is defined in YAML, and has the following top-level properties:

#### **`id`**
**Type**: string<br/>
This is a unique ID for the screen file, and is how YUI will identify the screen at runtime. The `id` property should match the filename, without the extension.

#### **`file_type`**
**Type**: `screen`<br/>
The `file_type` helps YUI understand what kind of file it is looking at, and can help catch certain errors where you might refer to the wrong kind of file accidentally. A Screen file should always have `file_type: screen`.

#### **`import`**
**Type**: Array of file path strings<br/>
The `import` property allows you to import other [[resources]] and [[interactions]] for use by the screen. File paths are relative to the location of the current file, so you may need to prefix the path with `../` etc. if you need to import a file in a different folder than that of the current file. See [[Importing Resources]] for more details.

#### **`resources`**
**Type**: resources map<br/>
The `resources` property lets you define [[resources]] directly in the screen file, without needing to `import` another file. This can be handy when doing quick iteration, or if you know a resource is only going to be used in this particular screen.

#### **`root`**
**Type**: [YUI Element](Elements)<br/>
The 'root' is where you put the actual YUI content to be rendered! This will almost always be a [[panel]], but you might also use a [Template](Templates) or [Fragment](Fragments) as you get more advanced.