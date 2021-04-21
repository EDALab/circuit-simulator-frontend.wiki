init.js documentation

The first 300 lines of codes are used to specify a default circuit. This circuit specification was created by the original author, more research will be needed to properly set it up.

At line 636, the icon variable is used to specify the svg images of the buttons' icon. The name of this each element in this icon variable should match the second part of the fab id specified in the index.html
(e.g., if the following lines exists in the index.html under the simulation and setting part, 
<div class="fab-container" tooltip="Static Output">
    <div class="fab" id="fab-staticOutput"></div>
</div>
There should exist an element named staticOutput in the icon variable.)