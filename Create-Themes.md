# Creating themes for kiwicookie
## Step I: Create Folder
Navigate to `kiwicookie/themes` and create a new folder. Name your folder with caution because this is going to be the name of your theme.

## Step II: Create Files
You will need to create at least three files in your newly created folder.
* index.php
* both.php

Index.php will contain the template for both Dutch and English languages, the 'both.php' file will contain template for the combination of both languages. Note that you don't have to create all files if you only want to support one language. The theme will generate errors if you select an unsupported language in your config though.

## Step III: Put some content in the files
### Warning: CSS
Because of the way this script works, normal CSS embedding in HTML won't work. You can still embed CSS on external servers though (You can upload your CSS to CloudApp or Dropbox and use the direct to the file in your theme).

If you do however want to store the stylesheet in your themefolder, you can create a style.php containing:
```php
<style type="text/css">
    #csshere {
       margin-left: 0px;
    }
</style>
```
Now you can embed that file in your PHP file by adding this line to the header of your file:
`<?php include("$currentDir/themes/yourthemename/style.php"); ?>`

### Statements
Since the last update of kiwicookie, the statements text isn't directly inserted into the theme. I've split the text up in parts and saved it in a language file so that people can easily edit the text and other translations would be easier to make. You can find the translationfiles in `kiwicookie/lang`.

You can find a snippet of the clean theme below, I think you should be smart enough to figure out that the `<?php echo VALUEHERE; ?>` parts are the bits of text you need to use in your own theme.

```html
<body>
	<h1><?php echo WARNING_TITLE1; ?></h1>
	<div class="info">
	<?php echo WARNING_P1; ?>
	
	<div id="buttons">
		<button onclick="window.location='<?php echo $current."/cookie_policy?a"; ?>'"><?php echo WARNING_ACCEPT; ?></button>
		<button onclick="window.location='<?php echo $current."/cookie_policy?d"; ?>'"><?php echo WARNING_DECLINE; ?></button>
	</div>
		
	<hr/>
		
	<div id="privacy">
		<h1><?php echo PRIVACY_TITLE1; ?></h1>
		<div class="info" style="font-size:13px;">
			<?php echo PRIVACY_P1; ?>		
			<h3><?php echo PRIVACY_TITLE2; ?></h3>
			<h5><?php echo PRIVACY_TITLE3; ?></h5>
			<?php echo PRIVACY_P3; ?>		
			<h5><?php echo PRIVACY_TITLE4; ?></h5>
			<?php echo PRIVACY_P4; ?>			
			<h5><?php echo PRIVACY_TITLE5; ?></h5>
			<?php echo PRIVACY_P5; ?>			
			<h5><?php echo PRIVACY_TITLE6; ?></h5>
			<?php echo PRIVACY_P6; ?>
			<h5><?php echo PRIVACY_TITLE7; ?></h5>
			<?php echo PRIVACY_P7; ?>		
			<h5><?php echo PRIVACY_TITLE8; ?></h5>
			<?php echo PRIVACY_P8; ?>			
			<h3><?php echo PRIVACY_TITLE9; ?></h3>
			<?php echo PRIVACY_P9; ?>
			<h3><?php echo PRIVACY_TITLE10; ?></h3>
			<?php echo PRIVACY_P10; ?>		
			<h3><?php echo PRIVACY_TITLE11; ?></h3>
			<?php echo PRIVACY_P11; ?>
			<div style="height: 5px;"></div>
				
			<button onClick="hide('privacy')">
				Verberg/Hide
			</button>
		</div>
	</div>

	<div id="cookies">
		<h1><?php echo COOKIES_TITLE1; ?></h1>
		<div class="info" style="font-size:13px;">
			<h3><?php echo COOKIES_TITLE2; ?></h3>
			<?php echo COOKIES_P2; ?> 		
			<h3><?php echo COOKIES_TITLE3; ?></h3>
			<?php echo COOKIES_P3; ?> 
				<ul>
					<li><?php echo COOKIES_LI1; ?></li>
					<li><?php echo COOKIES_LI2; ?></li>
					<li><?php echo COOKIES_LI3; ?></li>
				</ul>		
			<h3><?php echo COOKIES_TITLE4; ?></h3>
				<ul>
					<li><?php echo COOKIES_LI4; ?></li>
					<li><?php echo COOKIES_LI5; ?></li>
					<li><?php echo COOKIES_LI6; ?></li>
					<li><?php echo COOKIES_LI7; ?></li> 
				</ul>	
			<h3><?php echo COOKIES_TITLE5; ?></h3>
			<?php echo COOKIES_P5; ?>		
			<div style="height: 5px;"></div>
			<button onClick="hide('cookies')">
				Verberg/Hide
			</button>
		</div>
	</div>
</body>
```

Maybe just asked yourself the question: 'but what should I use when I'm editing the 'both' version of my theme?'. The answer is simple. You just add either `NL_` or `EN_` to the beginning of the constant name.
Here's an example: `<?php echo NL_WARNING_TITLE1; ?>`. This displays the cookiewarning title in Dutch, `<?php echo EN_WARNING_TITLE1; ?>` would display it in English. Please note that you can ONLY use these prefixed constants when you are editing the both file, using it in the template for English and Dutch will generate errors.

### Javascript/jQuery functions
The language file includes links to the cookie and privacy statement. The link's href is either '#cookie' or '#policy'. If you're editing the both file, the link's href will be '#cookie_nl' or '#cookie_en' (same applies for privacy).

There is also an onClick event supplied in the link. This event can be 'show('cookie')', 'show_en('cookie_en')', 'show_nl('privacy_nl')' and so forth. 

### Agree/Decline links
The PHP code below generates the accept and decline url. You can use these in simple a href's and other html elements that require links.

Agree url: `<?php echo $current."/cookie_policy?a"; ?>`    
Decline url: `<?php echo $current."/cookie_policy?d"; ?>`

Example link: `<a href="<?php echo $current."/cookie_policy?a"; ?>"><?php echo EN_WARNING_ACCEPT; ?></a>`

### PHP Extra Constants
Show creation date of statment: `<?php echo CHANGE_DATE; ?>`    
Show name of webstie: `<?php echo WEB_NAME; ?>`    
Destination for people that decline: `<?php echo REDIRECT_URL; ?>`

## Step IV: Test it out
Go to your config file and enter the name of your theme (also the name of your fodler) in the theme option.   
`define("THEME", "your_theme");`

## Step V: Submit your theme as a pull request
If you submit your theme as a [pull request](https://github.com/kiwiboom/kiwicookie/pull/new/master), we will most probably add it to kiwicookie so more people can use it. [More about pull requests](https://help.github.com/articles/using-pull-requests/)