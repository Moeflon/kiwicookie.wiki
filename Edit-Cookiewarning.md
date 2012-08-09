# Changing the cookiewarning in kiwicookie
## Step I: Determine which theme you're using
If you use the clean theme go to `script/lang/`, if you're using another theme go to 'script/lang/themes/' and select your theme.

## Step II: Determine the language-setting you're using
If you use the Dutch language, open nl.php; If you use the English language, open en.php and if you use the both languages, open both.php.

## Step III: Finding the cookiewarning in the language files
* Dutch: ctrl-f (cmd-f on osx) for `<h1>Deze site gebruikt cookies</h1>`, here you can find the cookiewarning.
* English: ctrl-f (cmd-f on osx) for `<h1>This site uses cookies</h1>`, here you can find the cookiewarning.
* Both: ctrl-f (cmd-f on osx) for `<h1>Deze site gebruikt cookies</h1>` for the Dutch cookiewarning and ctrl-f (cmd-f on osx) for `<h1>This site uses cookies</h1>` for the English cookiewarning.

## Step IV: Changing the head-text
* Dutch: Change `<h1>Deze site gebruikt cookies</h1>` in the preferred text. 
* English: Change `<h1>This site uses cookies</h1>` in the preferred text. 
* Both: Change `<h1>Deze site gebruikt cookies</h1>` in the preferred text for the Dutch cookiewarning and `<h1>This site uses cookies</h1>` in the preferred text for the English cookiewarning.

## Step V: Change the text of the warning
* Dutch: Go to `<div class="info">`, here you can find the text of the warning.
* English: Go to `<div class="info">`, here you can find the text of the warning.
* Both: Go to `<div class="info">`, here you can find the text of the warning under `<h1>Deze site gebruikt cookies</h1>` for the Dutch version and under `<h1>This site uses cookies</h1>` for the English version.

You can edit the code within the `<div id="info">` and the first `</div>` afterwards.
