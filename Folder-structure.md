This is the folder structure we need to develop
```
tech_team
	index.js
	package.json
	Package-lock.json
	.gitignore
	.eslintrc.json
	README.md
	node_modules

	connection
		db.js
	
	routes
		login_route.js
		register_route.js
		find_match_route.js
		saved_matches_route.js
		chat_overview_route.js
		chat_route.js
		profile_route.js
		edit_profile_route.js
		404_not_found_route.js

	views
		pages
			login.ejs
			register.ejs
			find_match.ejs
			saved_matches.ejs
			chat_overview.ejs
			chat.ejs
			profile.ejs
			edit_profile.ejs
			404_not_found.ejs
			
		partials
			head.ejs
			header.ejs
			footer.ejs
			nav_bar.ejs
			form.ejs
			delete.ejs

	static/public
		css
			(nog even naar build tools kijken)
			login.css
			register.css
			find_match.css
			saved_matches.css
			chat_overview.css
			chat.css
			profile.css
			edit_profile.css
			404_not_found.css

		images
			Hier komen de images
			
		scripts
			login.js
			register.js
			find_match.js
			saved_matches.js
			chat_overview.js
			chat.js
			profile.js
			edit_profile.js
			404_not_found.js

		upload
			Hier komen de upload van de database
		icons
			Hier komen de icons
```