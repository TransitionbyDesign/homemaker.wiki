*This adapted from the summary Charlie sent following the meeting with Jas and Nick on 16/9/2020*

# Decisions

Once Nick has iterated the Gatsby site to be as close to Jas' mockup as possible, CF and NS (maybe JL) will meet to approve (2pm Weds 23rd) and then Jas will iterate the designs along that route.

# Content

Nick is going to have a first go at getting closer to Jas's design aspirations. Prioritising:

 - The homepage explains the project and has two choice buttons, problems and solutions. Problems is pink. Solutions is blue.
    - Background pink/blue gradient as Jas has shown potentially using https://cssgradient.io/
 - The map should be full screen and fixed to the edge of the browser window
    - The map should be centred on Oxford at start but zooming and panning essential. If we can have an upper level zoom stop so people can't leave Oxford that would be good.
      - There is a toggle which filters between problems and solutions (Not a priority but if easy to do) as shown in the top right of Jas' image. We talked about Colouring London having a button toggle for changing the OS basemap
            image.png
    - There could be an icon in the bottom right which recentres and zooms out the map to its original settings. It doesn't have to locate where the person is and zoom to it (non-essential).
    - Adjusting the look of the leaflet popups with square edges and utilising the colour scheme which Jas will send through. (Not going with the multiple pop up windows appearing at the same time). The pop up icon grows when you click it to show which one is highlighted at any one time
    - Each pop up has a 'Read more' button which links to a page with it's own URL for shareability. Ideally this new page would appear as an overlay as per Jas third mock up page but if that's tricky then it's own page
 - Forestry has four content types to add which appear in the forestry dashboard sidebar 
    - Add text - with location for point
    - Add video - with location for point and youtube link embed
    - Add audio - with location for point and audio file upload
    - Add polygon - with location for point and GEOJSON layer upload
 - Above relies on CF turning Lucy's content overview into a website structure and especially how content type pages link to other pages where relevant. See [#19]
 - Each content type has a distinct icon (pen, play video triangle, musical note) which Jas will provide in two colours to reflect whether it's a problem or a solutions.

# Timeline

It was agreed there may be a need for an extra iteration

 - [Iteration 1] - has passed (11th September)
 - [Iteration 2] - finishes at the end of this week (18th September)
 - [Iteration 3] - 21st September to 2nd October
 - [Iteration 4] - 5th October to 16th October
 - NEW [Iteration 5] - 19th October to 30th October

*[Note that iterations are time-boxed development cycles, as per [iterative design], and not intended as stages or milestones in the style of [waterfall project]]*

# Actions
Decision and Actions following Homemaker meeting (17th Oct)
 - [ ] CF to give example data for each content type with demo of each (see [#18])
 - [ ] CF to give website structure and links that are attached (see [#19])
 - [ ] Nick to set up the forestry page
 - [ ] Nick to look into rounded edges of the leaflet pop ups, drop shadows and pop up windows
 - [ ] Nick to Look into sidebars
 - [ ] Nick to demo full screen map
 - [x] Jas to send through updated mockups, colour codes and Klima
 - [x] Jas to supply PNG and SVG for logos and placemarkers
 - [ ] Jas to set up a GitHub account

 - [ ] CF to add JL as a contributor
 - [ ] Ask NS whether he can use Gradients - can he use CSS
 - [ ] Ask NS whether the icon can go bigger


[Iteration 1]: https://github.com/TransitionbyDesign/homemaker/milestone/1
[Iteration 2]: https://github.com/TransitionbyDesign/homemaker/milestone/2
[Iteration 3]: https://github.com/TransitionbyDesign/homemaker/milestone/3
[Iteration 4]: https://github.com/TransitionbyDesign/homemaker/milestone/4
[Iteration 5]: https://github.com/TransitionbyDesign/homemaker/milestone/5
[#18]: https://github.com/TransitionbyDesign/homemaker/issues/18
[#19]: https://github.com/TransitionbyDesign/homemaker/issues/19
[waterfall project]: https://en.wikipedia.org/wiki/Waterfall_model
[iterative design]: https://en.wikipedia.org/wiki/Iterative_design