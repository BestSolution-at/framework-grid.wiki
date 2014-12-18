# What is XGrid
XGrid is a feature rich multi UI-Toolkit Grid/Table framework to display and edit business data in a table like structure as of today only a SWT implementation is available but implementation for JavaFX would be fairly easy to implement.

# What are the main features
* Java8 friendly API with @FunctionalInterface APIs when ever possible
* Flexible yet simple formatting of cell data
* Autofilter like you know them from Excel / OpenOffice
* Built-in sorting based on columns
* Easy integration into e4 applications

# What are the components
All components are OSGi bundles but the basic widget components are able to run outside an OSGi container
* Bundles who do not require OSGi
 * **at.bestsolution.framework.grid**: Is the basic API definition which is widget toolkit neutral
 * **at.bestsolution.framework.grid.swt**: Is the SWT implementation of the XGrid API
 * **at.bestsolution.framework.grid.model**: Definition of the configuration model allowing to configure XGrid through a configuration file instead of API calls
 * **at.bestsolution.framework.grid.emf**: Configures a XGrid instance through a configuration model instance
* Bundles who require OSGi