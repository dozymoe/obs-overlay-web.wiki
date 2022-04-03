-------------------
Technologies in Use
-------------------

Production Variant
==================

For the project and sub-projects structure, we are using https://github.com/dozymoe/fireh_runner/

You need https://obsproject.com/ obviously, and enable the plugin for obs browser source if it didn't come with OBS Studio.

For the web server we are using https://www.uvicorn.org/ an ASGI web server, asynchronous, this let us also fetch live chat messages in the background, in a single program, simplifies things.

For the web framework we are using https://www.starlette.io/ a lightweight ASGI compatible web framework, it serves web pages, assets files, websockets, perfect for our need.

For the templates or web pages we are using https://jinja.palletsprojects.com.

For retrieving YouTube live chat messages we are using https://aiogoogle.readthedocs.io, the current implementation will try to find the active live chat for google account user that authorizes the google OAuth client.

For the javascripts' side we are using https://mithril.js.org/ it is small and has no dependency, you can use other javascript framework or just plain javascripts.


Development Variant
===================

This is not enforcing, use any tools you are comfortable with to get the final for Production Variant.

To build resources/assets I am using https://github.com/dozymoe/pybuildtool it is a light abstraction over https://waf.io/ a meta build system.

To compile the css files I am using https://nodejs.org/ and https://sass-lang.com/ or you could just edit the css files without compiling first.