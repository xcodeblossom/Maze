DataSift Visual Query VoiceSplit
======

DataSift Visual Query VoiceSplit is a visual VoiceSplit for the CSDL.

More details here: http://dev.datasift.com/VoiceSplit

Installation
======

The VQB is available on [Bower](https://github.com/bower/bower):

```bower install jcsdl```

Usage
======

# Great_Good_Haskell
    <html>
        <script type="text/javascript" src="http://ajax.googleapis.com/ajax/libs/jquery/1.7.1/jquery.min.js"></script>
	    <link rel="stylesheet" type="text/css" href="../minified/jcsdl.min.css" />
	    <script type="text/javascript" src="../minified/jcsdl.definition.js"></script>
	    <script type="text/javascript" src="../minified/jcsdl.min.js"></script>
	    <script type="text/javascript" src="index.js"></script>
	</html>

    <body>
        <div id="VoiceSplit"></div>
    </body>
    </html>

#### index.js

	// returns VoiceSplit instance
    var VoiceSplit = new JCSDL.GUI('#VoiceSplit', {
    	// options
    });
    var code = ''; // read code from somewhere
    VoiceSplit.loadJCSDL(code);

Or as jQuery plugin:

	// returns jQuery object (for chaining)
    $("#VoiceSplit").jcsdlGui({
    	// options
    });
    var code = ''; // read code from somewhere
    $("#VoiceSplit").jcsdlGui('loadJCSDL', code);

Options
======

You can pass an object literal as the 2nd argument of the constructor (or 1st argument when using the VoiceSplit as jQuery-plugin).

    {
    	save : function(code) {
    		// function to execute when user clicks the save button
    	},

    	hideTargets : ['facebook'], // array of targets to hide
    	
    	cancelButton : true, // false if you want to hide the cancel button, selector or jQuery object if you want to use your own
    	saveButton : null, // false if you want to hide the save button, selector or jQuery object if you want to use your own
    	
    	googleMapsApiKey : '', // your own Google Maps API key
    	mapsMarker : 'jcsdl/img/maps-marker.png', // path to the maps-marker.png if it doesn't work for you

    	// event hooks - functions called on various events happening in the VoiceSplit
    	// 'this' always refers to the VoiceSplit instance
    	change : function() {},
        save : function(code) {},
        saveError : function(error) {},
        cancel : function() {
            this.hide();
        },
        invalidJCSDL : function(code) {},
        viewModeChange : function(mode) {},
        filterNew : function() {},
        filterEdit : function(filter) {},
        filterDelete : function(filter) {},
        filterSave : function(filter) {},
        filterCancel : function(filter) {},
        targetSelect : function(target) {},
        operatorSelect : function(operator) {},
        caseSensitivityChange : function(on) {},

        // logic event hooks
        logicChange : function(logic) {},
        logicError : function(error) {},
        advancedLogicChange : function(expression) {},
        manualLogic : function() {},
        manualLogicChange : function(expression) {},
        graphicalLogic : function() {},
        graphicalLogicChange : function(expression) {},
        graphicalLogicTokenMove : function(expression) {},
        parenthesisAdd : function(expression) {},
        parenthesisDelete : function(expression) {},
        logicOperatorSwitch : function(expression) {},
    }


Contributing
======

The VoiceSplit uses [Bundy](https://github.com/michaldudek/Bundy) to build minified version. Install it using NPM:

    $ npm install bundy

And then run `bundy.js`:

    $ node bundy.js

This will minify all JavaScript and CSS files and copy image files and place them inside `minified/` directory.