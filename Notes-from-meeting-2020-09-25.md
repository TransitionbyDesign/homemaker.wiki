Actions from meeting

## Charlie
- Obtain sample content from Lucy as per issue [#18][2]
- Provide site structure as per issue [#19][3]
- Add a `CNAME` DNS record for the `homemaker.transitionbydesign.org` hostname pointing to `transitionbydesign.github.io` as per [docs here][1]
- Help Nick to resolve issue [#21][4]

## Jas
- provide social media icons

## Nick
- When there is lots of content, pop-ups should not expand until they stretch off the screen, which then scrolls? There be scrollbars within the window.
- There *may* be many images per article displayed in the pop-ups
- When showing an article, disable the map behind, add a transparent gradient filter
- On mobile/small screens, pop-ups should look the same but with reduced sizes, optionally expanding over logo
- Ensure padding gap consistently present around pop-up windows

- Buttons - on mouse hover, switch to other colour (i.e. solution->problem, problem->solution colour), change instantly. There should be no underscore on the text.
- Investigate klima-bold font - is the bold loading properly?
- Remove default styles on text: `letter-spacing: .5` , `font-size: 1.2rem`
- Horizontal rules in pop-up windows should match thickness. Use thinner width of bottom rule.
- Keep larger pop-up window for asides/legend, it should be dismissable, and re-openable
- Set a minimum size for the legend window - maybe have the window slide down to the bottom on mobile.
- Region on the map should be the blue and pink pallette colours, with 50% opacity

- Drop the "solution/problem toggle" switch control for now
- Drop the "re-centre map" target control for now
- Keep the leaflet map "zoom in/out" control, top right
- Look into changing the map style, ideally greyscale like Colouring London, or Who owns Oxford

[1]: https://docs.github.com/en/free-pro-team@latest/github/working-with-github-pages/managing-a-custom-domain-for-your-github-pages-site#configuring-a-subdomain
[2]: https://github.com/TransitionbyDesign/homemaker/issues/18
[3]: https://github.com/TransitionbyDesign/homemaker/issues/19
[4]: https://github.com/TransitionbyDesign/homemaker/issues/21