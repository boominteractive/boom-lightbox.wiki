# boom-lighbox: A pure javascript responsive lightbox
		
# License
Developed by Jason Jakob, Boom Interactive Inc., boominteractiveinc@gmail.com
boom-lightbox is licensed under [MIT License](https://github.com/boominteractive/boom-lightbox/blob/master/LICENSE).
- 100% Free. boom-lightbox is free to use in both commercial and non-commercial work.</p>
- Attribution is required.This means you must leave my name, my homepage link, and the license info intact. None of these items have to be user-facing and can remain within the code.</p>
		
# Introduction
light weight (14k minified), fast and easy to implement, content can be youtube, audio, etc.

# Install
include the following in the head section

`<link rel="stylesheet" type="text/css" href="css/boom-lightbox/boom-lightbox.1.0.0.min.css" /><script type="text/javascript" src="js/boom-lightbox/boom-lightbox.1.0.0.min.js" />`

# Usage
Use the css class boom-lightbox on the container div that contains content. here is an example in the body section of the html page:

`<a href="#" onclick="boomLightBoxShow('divStatic');">Open Video in Static Lightbox</a>
    <div id="divStatic" class="boom-lightbox" style="display: none;">
    	<iframe id="ytplayer" width="720" height="405" src="https://www.youtube.com/embed/M7lc1UVf-VE" frameborder="0" allowfullscreen></iframe>
    </div>`
`<a href="#" onclick="boomLightBoxShow('divResponsive');">Open Content in Responsive Lightbox</a>
    <div id="divResponsive" class="boom-lightbox" style="display: none;">
        <p>This is responsive content</p>
    </div>`

Place the initialization of the lightbox at the end of the body like so:

`<script type="text/javascript">
    	 (function() { //document ready, init one or more lightbox divs
            boomLightBoxInit([{
                selector: 'divStatic',
                configs: { width: '721px', height: '406px' }
            },{
                selector: 'divResponsive',
                configs: { width: '60%', height: '60%' }
            }]);
        })();
    </script>`

# Browser Support
All known browsers