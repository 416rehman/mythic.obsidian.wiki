<%*
const generateMOC = (folderChoicePath) => {
	if (folderChoicePath != null) {
		new Notice(`Folder: ${folderChoicePath}`, 5000);
		let filesInFolder = new Array();
		console.log("folderChoicePath: " + `${folderChoicePath}`)
		filesInFolder =  app.vault.getMarkdownFiles().filter(file => {
			return file.path.includes(folderChoicePath)
		})
		const filesList = new Array();
		filesInFolder.forEach((file) => {
				filesList.push('\n - [[' + file.basename + ']]')
		});
		
		const content = filesList.filter(f=>!!f).sort((a, b) => a.toLowerCase().localeCompare(b.toLowerCase())).join('')
	
		// insert the list of files in the active file
		tR+=content
	} else {
		new Notice(`Failed to create MOC for ${folderChoicePath}`, 5000);
	}
}
_%>

# Project Mythic
<img src="https://github.com/416rehman/mythic.obsidian/assets/15690606/7b038bbf-db76-414a-aab2-73a7a234649d" width="50%" height="50%" align="center">

Welcome to a world where you can explore, build, farm, hunt, and survive. Our game combines elements of Diablo, Stardew Valley, and Rust to bring you a unique and thrilling experience. With a top-down perspective, you'll be able to journey through a vast world filled with hidden secrets and random encounters.

You have a wide range of abilities, perks, skills, and gear to choose from, so no two players will have the same journey. Plus, with player-made battlecries, you'll be able to harness the power of words and magic to gain an advantage in combat. Whether you're seeking a peaceful life on a farm or a more adventurous journey, this game has something for everyone.

This wiki serves as the Game Design Document for this project.

## Notes

<%*
generateMOC("Notes/") 
%>


## Drawings

<%*
generateMOC("Drawings/") 
%>