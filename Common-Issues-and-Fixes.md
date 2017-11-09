Listed below are some of the issues that we have run into while developing, and the fixes that we have found. If you run into something that isn't listed here, and find a solution, please add it to the list to help others that might run into it.

 - ### Require not found in embedded iframe:
   - Require is defined by nodejs and node integration was removed from iframe (see [Issue](https://github.com/electron/electron/issues/3675)).
   - Fix: Change `require("*.js")` to `top.require("*.js")`. This references the [topmost browser window](https://www.w3schools.com/jsref/prop_win_top.asp) (where node is integrated). 