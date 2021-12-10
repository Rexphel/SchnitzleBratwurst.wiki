## Overview
Sometimes a reRender of the main Window with all it's contents (eg. wenn display a new modal etc.) is needed.
Here, the reFRenderFunction helps.

## Method
      reRender(value , shouldfetch, fetch_type)


##Attributes

### `Value` Attribute (String)
should always be `_this.state_`

### `shouldFetch` Attribute (Bool)
if true, API is efetched before reRendering Page

### `fetch_type` Attribute (String)
Currently not in use