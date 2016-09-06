MARFEEL K SPIKES
=============================================

1. HTML CUSTOM ELEMENT SPIKE 
----------------------------
Put the initial content inside a custom element, without scripts, css or other external content to be executed 

a) `<mrf-viewNavigator> <script src="bldd"> </mrf-viewNavigator>`
  - For native implementation, it works
  - It doesn't work for polyfill

b) `<iframe is="mrf-viewNavigator"> <script src="bldd"> </iframe>`
- It works
- But it's malformed DOM
- If the browser has JS deactivated, content is not shown

c) Initial content is not inside an iframe


2. Swipe iframes via post message
---------------------------------
Works:

3. Column iframe resize
-----------------------

We need to end via post message the current size of the iframe when:
 - DomContentLoaded
 - Ad Loaded
 - Widget
 - Embeds

4. MadLoader
------------


5. AMP runtime
--------------

a) Using iframes
- We need to check if an AMP runtime inside an IFRAME properly receives scroll events

b) Using the new AMP Shell API

1. Create a working proof of concept with
	1. Service Worker
	2. AMP document
	3. Marfeel Shell
	4. Marfeel Shell uses the AMPShell API to show the AMP document

2. Check we can have 3 AMP shadow roots, and that we can swipe

3. Can we use AMP Shell without Service Worker -> without https
