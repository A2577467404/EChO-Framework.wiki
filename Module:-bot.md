# Class: check

## About

Used to detect prohibited words, but not automatically screened

You can customize prohibited words or use your own list of prohibited words. Simplified Chinese and British English are now supported, and more languages will be supported in the future

This feature was added in 0.1RC2 and will be improved over time

## How to use

### Function: text_check(text:str, mode:int)

Use the built-in thesaurus for checking

[Introduction of parameter]

Parameter: text

Text to check, STR only



Parameter: Mode

The mode used when checking

When entering 1, check simplified Chinese

When typing 2, check British English

### Function: text_check_self(text:str, raws:list)

Use a custom thesaurus for checking

[Introduction of Parameter]

Parameter: text

Text to check, STR only too



Parameter: raws

List of banned words, LIST only,

Automatically process list items as STR


### Function: check_url(text:str, bypass:bool=True)

Check if there is a URL in the string

[Introduction of Parameter]

Parameter: text

The text to check

Parameter: bypass

Whether to bypass whitelisted urls. Default is True

### Function: check_url_banned(text:str)

Check whether the string contains a blacklisted URL

[Introduction of Parameter]

Parameter: text

The text to check