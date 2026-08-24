Link to blueprint zip: https://github.com/factor1/developer-resources/tree/master/F1%20Small%20Site%20Blueprint

(f1-blueprint-3.0.zip is the most current version)

Link to demo theme: https://github.com/factor1/f1-demo-theme

## How to Import a Blueprint in Local

### Mac
1. Under your Mac's Finder menu, go to Go > Go to Folder
2. Enter `~/Library/Application Support/Local` in the field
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
        - **This blueprint will eventually be updated to run on the latest versions of Node.js and yarn. For now, this theme runs on node version 14.21.3 and yarn version 1.22.1.**
5. Create git repo and add to Github 
	- `git init`, `git add .` , `git commit -m “Initial commit of theme files”`
	- Create a new repository in Github and follow the instructions to commit an existing repo from the command line


#### Admin Updates 

1. Update the site name under Settings > General
2. Run any plugin/database updates if prompted
3. Under “Site Options,” update the header and footer logos
4. Update all menus under Appearance > Menus

* If ACF field groups are missing, there is a zipped `demo-theme-acf.json.zip` export within the theme that you can import under Custom Fields > Tools (but see note below regarding [version 2.14's ACF json sync feature](https://github.com/factor1/developer-resources/wiki/Factor1-Small-Site-Setup#acf-json-sync))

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
        - ** Note that in version 2.0, this step is no longer required. See [Version 2.0 New Features](https://github.com/factor1/developer-resources/wiki/Factor1-Small-Site-Setup#version-20-new-features) for details

- `assets/scss/parts/**`
	- Make any color/padding/misc style changes as needed

- `header.php `
	- Add a theme color to the meta theme color (line 12)

#### General Updates

Not every site will need all of the available features included in this blueprint. To keep things as simple as possible for the client in question, delete features that aren't needed. Refer to the site design/tech notes to determine which features can be deleted. 

For example, hero sections may not use background videos at all. If this is the case, delete the relevant ACF fields & code.

## Version 2.0 New Features 
In addition to the latest versions of WP & our regular plugins (as of 3/2023), version 2 comes with several new features & changes to the existing ACF groups. (A [new ACF zip](https://github.com/factor1/f1-demo-theme/blob/master/demo-theme-acf.json.zip) has also been included in the demo theme.)

See [How to Import a Blueprint](https://github.com/factor1/developer-resources/wiki/Factor1-Small-Site-Setup#how-to-import-a-blueprint-in-local) above for directions on importing [this blueprint](https://github.com/factor1/developer-resources/blob/master/F1%20Small%20Site%20Blueprint/f1-small-site-2.01.zip).

### Buttons 

#### 1 source of truth
Buttons are now controlled via 1 ACF group in the admin (the inactive, cloneable `Buttons` group) and via 1 component file in our [demo theme](https://github.com/factor1/f1-demo-theme), under `components/buttons.php`.  

#### Button preview windows
Within the button repeater group, you'll see a `Button Preview` ACF message field. Our theme appends a preview window to this field that displays what a button will look like on the front end for our users. 

This preview window will inherit the button styles [you set on the front end](https://github.com/factor1/developer-resources/wiki/Factor1-Small-Site-Setup#styling-updates) (make sure to align these with the classes set in the `Button Color` sub-field in the repeater). 

#### Version 2.14 update
As of version 2.14, the buttons component is cloned throughout the site as a "Group" clone field (instead of "Seamless"). This allows for a cleaner admin UI as well as the ability to use conditional logic as needed.

### Background images (hero & banner)
Background images are now also a cloneable ACF group, and by default are used within the Hero & Banner sections. 

There are options to select the thumbnail size (add options from your theme as needed) as well as percent-based horizontal and vertical alignment of the background image. There is also an option to include an overlay on the image.

#### Version 2.14 update
As of version 2.14, the background image component is cloned throughout the site as a "Group" clone field (instead of "Seamless"). This allows for a cleaner admin UI as well as the ability to use conditional logic as needed.

### Background color swatches (update acf)
There is now a cloneable `Background Colors` ACF group, which is cloned into sections like the Centered Text Block and to which you can add in theme colors as needed. 

In lieu of installing the ACF color swatches plugin, our theme now automatically appends color swatches to that list. 

### Available Shortcodes
Our theme now includes 3 shortcodes by default: `[name]`, `[social_links]`, `[social_share_links]`, and `[typewriter_text]`. Details as to options for these and how they work can be found under the `Shortcodes` tab in `Site Options`.

### Automated admin styles
Our theme now [automatically pulls various styles](https://github.com/factor1/f1-demo-theme/blob/master/assets/scss/admin-styles.scss) into the admin, so there is no longer a need to manually create an `editor-styles.css` file. 

### New Slider Library (SplideJS)
As of version 2.06, our demo theme uses [SplideJS](https://splidejs.com/guides/getting-started/) in place of Slick Slider. SplideJS doesn't not need jQuery so we save some processing power by this switch. 

### Font Awesome version
As of version 2.06, our theme defaults to using Font Awesome 6.

### New Blog Options
As of version 2.14, the blog now has an admin-selectable option of using either pagination or a "Load more" button on blog views. The blog also has the ability to customize meta data on blog archive views vs individual posts as well as a related posts section.

### Hidden/"Draft" Mode on Flexible Layout Sections
As of version 2.14, Page Sections now have a "Hide Section?" toggle that hides the section from the published page. This allows clients the ability to save a section in "Draft mode," so to speak, without having to delete it entirely.

Sections that are hidden will display a "Hidden" flag for easy admin navigation.
![Hidden flag](https://github.com/factor1/developer-resources/blob/master/F1%20Tools/hidden-mode.png)

### ACF JSON sync
As of version 2.14, ACF fields will now be saved into the theme via ACF's built-in json sync feature.

## Version 3.0 Updates

### `node` and `yarn` updates
As of v3.0, the blueprint now runs on the latest versions of Node (v24) and Yarn (as of the time of this writing). 

Additionally, tasks previously handled by Gulp (image compression and browsersync capabilities) have been migrated to existing managers, and Gulp has been removed.

### SCSS Changes
This theme no longer uses any SASS/SCSS `@import` statements, as this feature has been [deprecated](https://sass-lang.com/blog/import-is-deprecated/).

In general, `@use` replaces old `@import` statements, and namespacing has been added where necessary in SCSS component files. 

### Bulma.io
Ginger Grid is no longer included by default in the blueprint, as it is no longer actively maintained. 

This blueprint instead pulls certain features from the CSS framework [Bulma](https://bulma.io/). Specifically, the following features are included by default in this blueprint:
- [Grid](https://bulma.io/documentation/grid/fixed-grid/)
- [Container](https://bulma.io/documentation/layout/container/)
- [Flexbox](https://bulma.io/documentation/helpers/flexbox-helpers/), [typography](https://bulma.io/documentation/helpers/typography-helpers/), and [visibility](https://bulma.io/documentation/helpers/typography-helpers/) helpers

Bulma's framework includes many more modules that can be included as needed, but the ones listed above have been pulled in by default to recreate a similar grid framework to Ginger Grid.
