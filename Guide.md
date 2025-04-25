### Popup Manual

Add function showPopup(terms) on element :  
`<button id="terms-btn" type="button" onclick="javascript:showPopup(terms);">이용약관</button>`

Then include the files, rename the file to the same name as the JavaScript function but add a prefix `inc_` : 
`<? include $_SERVER['DOCUMENT_ROOT'] . "/inc/inc_terms.html"; ?>` 

Inside `inc_` file, the wrap id must be same as the JavaScript function :
 
`<div id="terms" data-pop-layer="layer" style="display:none;"></div>`
