Errors found in the project

1 In index.html line 2, I saw that the <html > tag lacks language = en, Its severity is high and it affects users who rely on assistive technologies.
2 in index.html, line 11, I saw that the logo image lacks alternative description text. Its severity is medium and it affects users who rely on assistive technologies. 
3 in index.html file in the head section that runs from line 4 to 7, it lacks page resposiveness tahs. Its severity is high and it affects users who rely on mobile devices. 
4 zIn Index.html file in the body section I saw that it lacks proper <header> <nav> and <footer> tags. It's severity is medium and it affects the page semantics and also users who rely on assistive technologies.
5 in the index.html part, from line 27-32, I saw that the buttons lack labels. It's severity is m=high and it affects users who rely on assistive technologies.
6 In the style.css file on lines 138, 156, and 161 there are wrong hex codes formats for the colors. Its severity is low. It affects the intended design of the page. 
7 in app.js on line 100, it uses http over https to fetch data. Its severity is high and it affects the security of tha site and it affects all users who access the website. 
8 In app.js line 100, it straight went to fetch data before it checks the responsiveness of the api, its severity is medium and it affects the data the page should display in case of there is no connection or the API can not be reached.
9 In app.js on line 103, it lacks one more .then function that was supposed to parse the response and feed it to the weather section, because of that the page is displaying that the weather is "loading", Its severity is high and it affects every user who wants to check the weather.
10 In app.js after line 103 it lacks .catch stetement that will catch errors and shows message gracefully to users in case of connection failure or being unable to reach the API , instead of showing a vague or empty message. Its severity high and it will affect all users when there is a problem reaching the API.

Light House results
_____________________________________________________________________
|Device Mobile    |            Before my fix|          After my fix |
|Performance      |             86          |                       |
|Accessibility    |             56          |                       |
|Best practices   |             77          |                       |
| SEO             |             82          |                       |
_____________________________________________________________________

_____________________________________________________________________
|Device Desktop   |           Before my fix |          After my fix |
|Performance      |             100         |                       |
|Accessibility    |             56          |                       |
|Best practices   |             77          |                       |
| SEO             |             82          |                       |
_____________________________________________________________________
