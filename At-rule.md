At-rule list

* @charset
* @import
* @namespace
* Nested at-rules
    * @media
    * @supports
    * @document
    * @page
    * @font-face
    * @keyframes
    * @viewport
    * @counter-style
    * @font-feature-values
        * @swash
        * @ornaments
        * @annotation
        * @stylistic
        * @styleset
        * @character-variant

```javascript
const atRulesArr = ['@charset', '@import', '@namespace', '@media', '@supports', '@document', '@page', '@font-face', '@keyframes', '@viewport', '@counter-style', '@font-feature-values', '@swash', '@ornaments', '@annotation', '@stylistic', '@styleset', '@character-variant'];
const atRulesReg = /@charset|@import|@namespace|@media|@supports|@document|@page|@font-face|@keyframes|@viewport| @counter-style|@font-feature-values|@swash|@ornaments|@annotation|@stylistic|@styleset|@character-variant/;
```
