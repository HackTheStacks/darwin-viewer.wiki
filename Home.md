Welcome to the darwin-viewer wiki!

# Questions

* Where should web app and API be hosted?
* User input for flagging images that have no text / are not of interest?

# Requirements

* Should be a web app (so we can run it on any OS; in the future package as native app?)
* Work offline / easily run locally
* Responsive design / work on range of screen sizes (though nothing smaller than a tablet for now)
* Touch capability!

# UI Features

* Display one "test" image with ~10 potential matches
* Images should be interactive -- resizing, translating, rotating
* Switch between opaque and some level of translucence
* User should be able to overlap images to align edges (images must sit in same container)
* Context about edges
* User inputs: Yes, No, Unknown
* After user answers on all 10 suggested matches, load new test image with 10 new suggested matches
* Flag in database for user response to a pair (yes, no, unknown)