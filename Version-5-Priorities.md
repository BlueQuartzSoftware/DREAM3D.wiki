### M Groebrer ###
+ Fix XDMF writing for data sets with "NxM" matrix scalar arrays
+ Write "Read v4 DREAM3D File" filter

### M Jackson ###
   Gui work to do
+ Comparison Widget does not show existing comparisons as read from a pipeline file
+ Add widget that shows current Data Container Array Layout so the user has an idea of what exists at any given point in the pipeline
+ Preflight: Only preflight starting from the filter that was changed.
+ Show array information in the GUI for each Data Array
+ When a pipeline is being read from disk, any filter with an "input/output" file or path should pop up a dialog to the user to verify those paths or allow them to pick a new one.
+ Add an actual "Preferences/Settings" dialog that allows the user to set things like where the Favorites are stored, where the Prebuilts are, when to check for updates and other things like that.
+ Remove GUI functionality that is not working such as menu items


+ Remove Menu items from the "Pipeline" menu that are not implemented
+ Implement Copy/Paste of a filter in the Pipeline View.
+ Highlight or mark the individual filter widgets on the input widget if they need to be set.
+ Highlight or mark the "Advanced" "gear" icon or pulse it when there are issues that the user needs to address.
+ Create a much improved searching functionality for finding filters based on Name, Human Label, Filter Parameters.
+ Implement QAssistant as "DREAM3D Assistant" to allow users to search the documentation.

** Completed **
+ Basic Filter Inputs and Advanced Filter inputs should have different backgrounds or borders to better define them. What I would really like to do is to move the advanced onto the "basic" tab and have some sort of animation to _disclose_ the advanced when the user clicks some widget.
+ **Generate Ensemble Statistics** needs a Custom GUI developed
+ Link multiple "Q_PROPERTY" to a single "Conditional" checkbox.
+ **Convert Hex Grid to Square Grid** Needs a custom GUI developed
+ Highlight the filter Widget when there are errors or warnings instead of border color.
+ Updating favorite pipelines removes pre-flight errors

### M Shah ###
+ Test all the Workshop Pipelines
+ Update the remaining Synthetic Files that are used in the prebuilt pipelines


## Everyone ##
+ Update documentation for all the filters.
+ Create tutorials for web
+ Start a YouTube Channel
+ Post tutorial videos for version 5