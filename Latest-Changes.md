###Changes
* Moved to Bootstrap 3 (improved styles and responsiveness)
* Moved from Google Charts to HighCharts
* Better date range selection on breakdown page and stylized "Show Unattended" checkbox
* The Points Table now loads 8 times faster when it's full of events
* Event info now shows on click instead of on hover on the table
* Photos of Slivkans next to their names on the points submission form! Try hovering over the photos.
* Whenever a request to the server is made, a loading bar appears at the top of the page. This bar has no relation to the actual load time, but it makes it feel like something is happening

###Technical Mumbo Jumbo
* Streamlined the production flow (Grunt, Bower, RequireJS, JSHint, QUnit)
* ...which also means the assets are concatenated and minified. So not that anyone will notice, but load time should be improved

###Photos!
* Breakdown Date Range:
    * Before:
    * ![Before](http://i.imgur.com/hdLphyA.png)
    * After:
    * ![After](http://i.imgur.com/kOgWp00l.png)
* Breakdown Show Unattended:
    * Before:
    * ![Before](http://i.imgur.com/dW6D6PF.png) 
    * After:
    * ![After](http://i.imgur.com/4DkMPUX.png)
* Breakdown Pie Graph:
    * Before:
    * ![Before](http://i.imgur.com/qSgAvzb.png)
    * After:
    * ![After](http://i.imgur.com/qkffrKr.png)
* Submission Slivkan Autocomplete:
    * Before:
    * ![Before](http://i.imgur.com/ZOy9kgR.png)
    * After:
    * ![After](http://i.imgur.com/emPb6SD.png)
* Submission Inputs
    * Before:
    * ![Before](http://i.imgur.com/d0gJr08.png)
    * After:
    * ![After](http://i.imgur.com/n7zfQlR.png)