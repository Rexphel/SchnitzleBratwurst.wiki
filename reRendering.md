## Overview
Sometimes it is needed to rerender the main Window with all it's contents (eg. wenn display a new modal etc.)
Here, the reFRenderFunction helps.

## Method

    {
      reRender(value ,shouldfetch, fetch_type)
    }

##Attributes

### _Value_ Attribute (String)
should always be _this.state_

### _shouldFetch_ Attribute (Bool)
if true, API is efetched before reRendering Page

### _fetch_type_ Attribute (String)
Currently, not in use