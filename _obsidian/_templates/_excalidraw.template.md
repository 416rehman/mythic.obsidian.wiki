---
excalidraw-plugin: parsed
tags:
  - excalidraw
---

![[<% tp.file.title %>.svg]]
<%*

	let file = tp.file.find_tfile("_Sidebar");  
	if (file) {
		let contents = await tp.file.include("[[_sidebar.template]]");
		await this.app.vault.modify(file, contents);
	}


	file = tp.file.find_tfile("Home");
	if (file) {
		contents = await tp.file.include("[[_home.template]]");
		await this.app.vault.modify(file, contents)
	}

%>
# Text Elements

%%
# Drawing
```json
{"type":"excalidraw","version":2,"source":"https://github.com/zsviczian/obsidian-excalidraw-plugin/releases/tag/2.0.20","elements":[],"appState":{"gridSize":null,"viewBackgroundColor":"#ffffff"}}
```
%%