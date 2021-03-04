Link to blueprint zip: https://github.com/factor1/developer-resources/tree/master/F1%20Small%20Site%20Blueprint

(f1-small-site-1.01.zip is the most current version)

Link to demo theme: https://github.com/factor1/f1-demo-theme

## How to Import a Blueprint in Local

1. Under your Mac's Finder menu, go to Go > Go to Folder
2. Enter `~/Library/Application Support/Local by Flywheel` in the field
3. Put the .zip folder in the blueprints subfolder

The blueprint should now be an option when creating a new site in Local


## Site Installation

### Create a new Site in Local using the blueprint from above

This blueprint should include both the plugins and a theme named `f1-demo-theme`


### Update the demo theme for your project 

#### Theme Updates

1. Update the theme’s directory name to your project’s name (you will need to reselect the theme under Appearance > Menus in the Admin)
2. In Terminal, navigate into the demo theme directory

	`cd path/to/wp-content/themes/f1-your-theme-name`
3. Update the following files:
	- `.env` - Update the url with the development domain found in Local 
	- `style.css` - update the information here
	- `package.json` - update the theme name here
4. Package Installation
	- Run `yarn` to install theme packages
	- Run `yarn build` to compile theme assets
5. Create git repo and add to Github 
	- `git init`, `git add .` , `git commit -m “Initial commit of theme files”`
	- Create a new repository in Github and follow the instructions to commit an existing repo from the command line


#### Admin Updates 

1. Update the site name under Settings > General
2. Run any plugin/database updates if prompted
3. Under “Site Options,” update the header and footer logos
4. Update all menus under Appearance > Menus

* If ACF field groups are missing, there is a zipped `demo-theme-acf.json.zip` export within the theme that you can import under Custom Fields > Tools

#### Styling Updates

Here is a brief list of files that will likely need changes for your theme

- `inc/enqueues.php` - include any missing assets (Font Awesome, Google Fonts, Typekit, etc)

- `assets/scss` - make any needed changes to the following files
	- `settings/_variables.scss`
	- `globals/_typography.scss`
	- `mixins/_sugar.scss` (a buttons mixin lives here)
	- `components/_nav.scss`
	- `components/_social-menu.scss`
	- `components/_buttons.scss`
	- `components/_menu-icon.scss`
	- `components/_pagination.scss`
	- `components/_forms.scss`

- `inc/tweaks.php`
	- Add theme colors to the `custom_editor_colors` function 
	- Add any special typography classes to the `custom_wysiwyg_options` function
	- Update the `custom_loginlogo` function

- `dist/editor-styles.css`
	- Add the CSS styles for the site typography here (use `assets/scss/globals/_typography.scss` as a reference)

- `assets/scss/parts/**`
	- Make any color/padding/misc style changes as needed

- `header.php `
	- Add a theme color to the meta theme color (line 12)
