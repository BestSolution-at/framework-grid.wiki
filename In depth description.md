# API Basics
The API is designed to use Java8 `@FunctionalInterface` as much as possible so that almost all functionality can be implemented using Lambda-Expression and Method-References. The implementations internally make use of Java8 streams. Therefore, you need to use Java8 to make use of XGrid.

Another central API design decision is that all properties you can set are implemented through `Property` which similar to JavaFX Property-API allows you to observe them.

# The XGrid API
## Basics
* `XGrid`: Is the basic interface to interact with. It's used to configure your grid and interact with it.
* `XGridColumn`: Is the basic interface to configure columns and cells in them
* `XSelection` & `XCellSelection`: Represent a row selection in the grid or if the grid is in Cell-Selection mode the selection of the cells

The main concept of the XGrid is a **cell** which is made up of a domain object which is translated into a textual and graphical representation. 

The domain object representing a row is configured through the `XGridContentProvider<R>` which provides indexed access to the content with `R getElementAt(int)` and the total number of domain elements with `int size()`.
```java
XGridTable<Person> t = ...;
t.contentProviderProperty().set(
  new ListGridContentProvider<Person>(/* get a list of persons */));
```
The domain value configured through the `Function<R,C>` is passed to `<C> XGrid<R>.createColumn(String,Function<R,C>)` which is consulted by the XGrid for each row/column pair in the table.
```java
XGridColumn<Person,String> f = t.createColumn("firstname",p -> p.getFirstname());
XGridColumn<Person,Date> b = t.createColumn("birthday",p -> p.getBirthdate());
```
The domain value of a cell is presented by default as a text value by calling the domain object's `toString`-method or can be adjusted by setting a custom `CellDataFunction<R,C,CharSequence>` on the column's `textFunctionProperty`.
```java
XGridColumn<Person,Date> b = t.createColumn("birthday",p -> p.getBirthdate());
b.textFunctionProperty().set((p,o) -> DateFormat.getDateInstance().format(o));
```
## Selection & Selection modes
As of now the grid allows 2 types of selection modes:
* `SINGLE_ROW`: Only one **row** at a time can be selected ![](https://github.com/BestSolution-at/framework-grid/blob/master/releng/at.bestsolution.framework.grid.doc/images/grid-row-selection.png)
* `SINGLE_CELL`: Only one **cell** at a time can be selected ![](https://github.com/BestSolution-at/framework-grid/blob/master/releng/at.bestsolution.framework.grid.doc/images/grid-cell-selection.png)

The selection mode represented by the `XGrid.SelectionMode` Enum and can be modified by changing the XGrid property `selectionModeProperty`.

Tracking the current selection is done by registering a `ChangeListener` in XGrid's `selectionProperty` which is informed when the selection changes. If the selection mode is `SINGLE_CELL` you'll get a `XCellSelection` otherwise a `XSelection`.

```java
t.selectionProperty().addChangeListener(this::handleSelectionChange);

void handleSelectionChange(Property<XSelection<Person>> property, XSelection<Person> oldValue, XSelection<Person> newValue) {
 if( newValue instanceof XCellSelection ) {
  for( XGridCell<Person,Object> c : ((XCellSelection<Person>)newValue).getCells() ) {
   System.err.println("Data: " + c.getCellValue());
  }
 } else {
  System.err.println("Selected Person:" + newValue.getFirst());
 }
}
```

### Meta-Data information
XGrid and XGridColumn allow you to attach meta informations to rows and cells by using:
* `XGrid#metaDataFunctionProperty : Property<RowMetaDataFunction<R>>`
* `XGridColumn#metaDataFunctionProperty : Property<CellMetaDataFunction<R,C>>`

which are delivered as part of the `XSelection#getRowMetaData()`/`getCellMetaData()` and `XGridCell#getCellMetaData()`.

```java
XGridTable<Person> t = new SWTGridTable<>(s, SWT.BORDER | SWT.H_SCROLL | SWT.V_SCROLL);
t.metaDataFunctionProperty().set(
  r -> Collections.singletonList(
    new DefaultXGridRowMetaData<Person>(r, "Person Object", "persongrid/person")));

XGridColumn<Person, String> c = t.createColumn("firstname", p -> p.getFirstname());
c.labelProperty().set("Firstname");
c.metaDataFunctionProperty().set( ( rv, cv ) -> 
  Collections.singletonList(
    new DefaultXGridCellMetaData<Person>(rv, cv, "Person Firstname", "persongrid/person/firstname")));

// ....
t.selectionProperty().addChangeListener( (p,o,n) -> {
 if( n != null ) {
  System.out.println(n.getRowMetaData());
  if( n instanceof XCellSelection<?> ) {
  XCellSelection<Person> cn = (XCellSelection<Person>) n;
   for( XGridCell<Person, ?>  c : cn.getCells() ) {
    System.out.println(c.getCellMetaData());
   }
  } else {
   System.out.println(n);
  }
 }
});
```

## Sorting

![](https://github.com/BestSolution-at/framework-grid/blob/master/releng/at.bestsolution.framework.grid.doc/images/sort-combined.png)

XGrid supports sorting by column and additionally provides a way to define a default sort through the following APIs:
* `XGrid#defaultSortProperty : Property<Comparator<R>>` - the default sorting of the grid if not sorted by any column
* `XGridColumn#sorterProperty : Property<Comparator<R>>` - the sorting for the column
* `XGridColumn#sortingBehaviorProperty : Property<SortingBehavior>` - Currently the following types are possible `UP_DOWN` and `UP_DOWN_DEFAULT` defined in `SortingBehavior` Enum

The default `Comparator` for `XGridColumn#sorterProperty` uses the domain value of the cell if it is of type `Comparable` or otherwise the value returned by the text representation of the cell.

## Filtering

![](https://github.com/BestSolution-at/framework-grid/blob/master/releng/at.bestsolution.framework.grid.doc/images/filter.png)

Excel like filters on column values are supported through the following APIs:
* `XGridColumn#autoFilterTypeProperty: Property<AutoFilterType>` - the supported types are `NONE`, `DROPDOWN`, `TEXT`
* `XGridColumn#autoFilterTextFunctionProperty: Property<CellDataFunction<R, C, CharSequence>>` - function used to convert the cell value into a value that is presented in the filter element in the header
* `XGridColumn#autoFilterMatcherFunctionProperty : Property<CellValueMatcherFunction<R, C, Object>>` - the real filter function who tries to match a filter value to cell values
* `XGridColumn#autoFilterDataSupplierProperty : Property<Supplier<List<AutoFilterEntry<R, C, Object>>>>` - for the `DROPDOWN` one can define special values like "all", ... 

## Column Alignment & Sizing

XGrid allows you to control the horizontal alignment of cell values and provides you multiple properties to customize and constrain the sizing of columns:
* `XGridColumn#alignmentProperty: Property<Alignment>` - the supported types are `LEFT`, `CENTER`, `RIGHT` where `LEFT` is the default
* `XGridColumn#autoWidthProperty: Property<Boolean>` - if set to `true` the column resizes itself according to the content
* `XGridColumn#maxWidthProperty: Property<Integer>` - if set to a **none** `null` value the column can not be resized to exceed the value
* `XGridColumn#minWidthProperty: Property<Integer>` - if set to a **none** `null` value the column can not be resized to go below the value

## Cell value configuration

XGrid cells are able to display 2 distinct informations:
* a text value
* a graphic

Both values are calculate from the domain value provided by cell value function configured with `XGridColumn#cellValueFunctionProperty : Property<Function<R, C>>` consulting:
* `XGridColumn#textFunctionProperty: Property<CellDataFunction<R, C, CharSequence>>` - converts the value into a `CharSequence` e.g. `String`, by default simply the domain values `toString()` method is called
* `XGridColumn#iconFunctionProperty: Property<CellDataFunction<R, C, URI>>` - converts the value into an URI to resolve an icon from it, by default `null` is returned

# The Configuration Model

Instead of setting up an XGrid through direct API calls it is often easier and more powerful to do it through a configuration file which is loaded from the filesystem, network, etc. This allows you to update your UI without redeploying the application, load different configurations based on the logged in user, ... .

The default configuration model coming with XGrid is defined through an Ecore-Model and depends on EMF. All features available through the programming API is available as well through the configuration model.

Setting up an XGrid through a configuration is as simple as:
```java
XGridTable<Person> t = ...;
MGridConfigurationSet currentConfig = ...;
EmfGridTableConfigurator.configure(table, currentConfig);
```

The general idea of the configuration model is that:

1. You define all columns you want to use in a grid (`MGridColumn`)
1. Create 1 .. n `MGridConfiguration`s
1. Package a view and an export the configuration in a `MGridConfigurationSet`

So your configuration model looks like this:
```text
MGrid
 + MGridColumn (firstname)
 + MGridColumn (lastname)
 + MGridColumn (birthdate)
 + MGridConfiguration (all-columns) 
   + MGridConfigurationColumn 
     + column : [ MGridColumn (firstname) ]
   + MGridConfigurationColumn 
     + column : [ MGridColumn (lastname) ]
   + MGridConfigurationColumn 
     + column : [ MGridColumn (birthdate) ]
 + MGridConfiguration (all-columns-export) 
   + MGridConfigurationColumn 
     + column : [ MGridColumn (lastname) ]
   + MGridConfigurationColumn 
     + column : [ MGridColumn (firstname) ]
   + MGridConfigurationColumn 
     + column : [ MGridColumn (birthdate) ]
 + MGridConfiguration (min-columns)
   + MGridConfigurationColumn 
     + column : [ MGridColumn (firstname) ]
   + MGridConfigurationColumn 
     + column : [ MGridColumn (lastname) ]
 + MGridConfigurationSet (admin)
   + viewConfiguration : [ MGridConfiguration (all-columns) ]
   + exportConfiguration : [ MGridConfiguration (all-columns-export) ]
 + MGridConfigurationSet (guest)
   + viewConfiguration : [ MGridConfiguration (min-columns) ]
```

## Configurations and ConfigurationSets

The following configuration elements are used to create configurations and configuration sets:

* `MGrid` - Root element of holding all columns, configuration, configurationsets, metadata and localization values
 * `columns : List<MGridColumn>` - List of all all columns that can be used in configurations
 * `configuration : List<MGridConfiguration>` - List of all configurations that can be used in configurationsets
 * `configurationSets : List<MGridConfigurationSet>` - List of all configurationsets that can be used to configure an XGrid instance
 * `resources : List<MResourceBundle>` - List of resource bundles to use for localization features of the grid
 * `metaDataList : List<MMetaData>` - List of meta data to configure row meta data of an XGrid
* `MGridConfigurationSet` - A configuration set combines a view and export configuration and is used to configure an XGrid instance
 * `viewConfiguration : [ MGridConfiguration ]` - Configuration used to configure the UI representation of the grid
 * `viewSelectionMode : MSelectionMode` - The selection mode used by the UI instance
 * `exportConfiguration : [ MGridConfiguration ]` - Configuration used to configure the export of the grid
 * `defaultSortColumn : [ MGridColumn ]` - Default sort column used by the grid
 * `name : String` - Name to indentify a configuration set
* `MGridConfiguration` - A configuration groups a set of columns to be used when creating configuration sets
 * `columns : List<MGridConfigurationColumn>` - list of columns used in this configuration
 * `name : String` - name of the configuration to identify it
* `MGridConfigurationColumn` - Used to reference an MGridColumn in a configuration
 * `column : [ MGridColumn ]` - reference to a column
* `enum MSelectionMode` - Enumeration defining the selection mode the grid uses. Possible values are: 
 * `SINGLE_ROW` : select one row at a time
 * `SINGLE_CELL` : select one cell at a time

## Column configuration

* `MGridColumn` - Define the setup of a column in the UI or when exported
 * `id : String` - id to be used to identify the column in the `XGrid`
 * `titleKey : String` - key used to look up the column's title value in `MResourceBundleEntry`
 * `minWidth : Integer` - if set to none `null` the min width of the column
 * `maxWidth : Integer` - if set to none `null` the max width of the column
 * `autoWidth : boolean` - if set to `true` the column will auto-size itself to the content
 * `cellValueFunction : MCellValueFunction` - defines how to calculate the domain value displayed in a cell
 * `cellTextFunction : MCellTextFunction` - defines how to calculate the cell text value displayed in a cell
 * `alignment : MAlignment` - defines the alignment to be used for the column
 * `autoFilterConfiguration : MAutoFilterConfiguration` - configures the auto filter feature of the column - if `null` no auto-filtering is displayed
 * `sortingBehavior : MSortingBehavior` -  defines the sorting behavior of the column
 * `metaDataList : List<MMetaData>` - defines a list of meta data to be used for cell-meta data
* `MBooleanGridColumn` - A subclass of `MGridColumn` which is rendering `boolean` values
* `MCellValueFunction` - Abstract base class to configure cell value functions
* `MPathCellValueFunction` - A cell value function that uses a feature-path to retrieve a value 
 * `segments : List<MPathSegment>` - List of segments to walk from the root object to retrieve the final value e.g. [ "address", "street" ]
* `MPathSegment` - A segment to navigate from a root object to a leaf value
* `MSimplePathSegment` - A simple path segment e.g. "firstname", "address", "street"
 * `featureName : String` - name of the current objects feature you want to retrieve
* `MCellTextFunction` - Abstract base class to configure the textual representation of the value retrieved from the `MCellValueFunction`
* `MFormattedCellTextFunction` - A subclass of `MCellTextFunction` which uses format patterns to format domain values like numbers and dates
 * `formatType : MFormatType` - the formatter type to use 
 * `pattern : MPattern` - the pattern to be used by the formatter
* `MPattern` - Abstract base class of patterns
* `MStringPattern` - Subclass of `MPattern` which uses the string value as the format passed to the formatter instance 
 * `pattern : String` - the format e.g. dd/MM/yyyy, #,##0.00, ...
* `MReferencePattern` - Subclass of `MPattern` which looks up the format in `MResourceBundle` and allows you apply different patterns based on the locale
 * `patternKey : String` - key used to locate the `MResourceBundleEntry` this allows you to e.g. use "dd.MM.yyyy" for german locales and "MM/dd/yyyy" for the US
* `enum MFormatType` - supported format types are:
 * `NUMBER` - formatter used is `DecimalFormatter`
 * `DATE` - formatter used is `SimpleDateFormatter`
* `enum MAlignment` - supported column alignments are:
 * `LEFT` - align column to the left
 * `CENTER` - align column to the center
 * `RIGHT` - align column to the right
* `enum MSortingBehavior` - 
 * `UP_DOWN` - 1 click sort up, 2nd click sort down, 3rd click up, ...
 * `UP_DOWN_DEFAULT` - 1 click sort up, 2nd click sort down and 3rd click return to default

### Autofiltering
* `MAutoFilterConfiguration` - is the base class for auto filter configuration types
* `MComboAutoFilterConfiguration` - the filter data is presented as a drop down which is made up from the distinct values in the column and additional custom elements `MTextAutoFilterEntry`
 * `predefinedValues : List<MTextAutoFilterEntry>` - additional entries to display beside the ones derived from the cell values
 * `defaultSelection : [MTextAutoFilterEntry]` - the default selected item in the combo
 * `cellTextFunction : MCellTextFunction` - function to extract the value to display
* `MFreeTextAutoFilterConfiguration` - the filter is presented as a text field which matches the values using string comparison
 * `matchType : MAutoFilterMatchType` - type to use for matching values
* `MAutoFilterEntry` - base class for entry types
* `MTextAutoFilterEntry` - text entry used only internally
* `MDefaultAutoFilterEntry` - default entry displayed as part of the combo e.g. ALL, EMPTY, NOT_EMPTY filters
 * `type : MDefaultAutoFilterEntryType` - the entry type's possible values are ALL, EMPTY, NOT_EMPTY
* `enum MDefaultAutoFilterEntryType` - types for the `MDefaultAutoFilterEntry`
 * `ALL` - no filter
 * `EMPTY` - only empty cells are shown
 * `NOT_EMPTY` - only cells with content are shown
* `enum MAutoFilterMatchType`- type used by the `MFreeTextAutoFilterConfiguration` for matching entries
 * `SUBSTRING` - Matching is done by searching if the given string is a substring of the cell value

## Localization support

A grid configuration can be localized completely by defining MResourceBundles for the languages you want to support.

* `MResourceBundle` - A set of translations for a locale
 * `locale : String` - the locale
 * `entries : List<MResourceBundleEntry>` - translated keys
* `MResourceBundleEntry` - A key value pair 
 * `key : String` - the key for the translation
 * `value : String` - the real translated value

## MetaData support

To provide meta informations with the selection the grid allows you to configure those informations which can be used e.g. by e4 to publish informations on the event bus when a selection has changed

* `MMetaData` - base object for meta data
 * `topic : String` - the topic of the meta data which is used as the topic when publishing information on the e4 event bus
* MSimpleMetaData - a simple meta data definition
 * `metaDataValue : String` - simple meta data value as a string

# The XGridComponent API

The component API is a highlevel integration API which allows one to integrate a grid component into an e4 application by using DI or placing the component class directly into an `MPart#contributionURI`

There are 3 bundles involved in the highlevel API:
* **at.bestsolution.framework.grid.component** - the platform and toolkit neutral parts including the really used XGridTableComponent
* **at.bestsolution.framework.grid.component.e4** - integration of `XGridTableComponent` into an e4 application
* **at.bestsolution.framework.grid.component.emf** - integration to load `XGridTableConfiguration`

Using the `XGridTableComponent` is fairly simple. The only thing you need to provide is a custom implementation of `XGridContentProviderProvider` which is responsible for loading the content and registering it as an OSGi-Service.

## Sample

**A custom provider**
```java
public class SampleContentProviderProvider implements XGridContentProviderProvider {
 @Override
 public boolean applies(String descriptor) {
  if( descriptor.equals("myData") ) {
    return true;
  }
  return false;
 }

 @Override
 public <R> XGridContentProvider<R> getContentProvider(String descriptor) {
  URI uri = URI.createURI(descriptor.substring("sample:".length()));
  ResourceSet set = new ResourceSetImpl();
  Resource resource = set.getResource(uri, true);
  return new EListGridContentProvider<R>(resource.getContents().get(0),
   PersonPackage.Literals.ROOT__PERSONS);
 }
}
```

**DS-Registration**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<scr:component xmlns:scr="http://www.osgi.org/xmlns/scr/v1.1.0" name="at.bestsolution.framework.grid.e4.sample.content">
   <implementation class="at.bestsolution.framework.grid.e4.sample.SampleContentProviderProvider"/>
   <service>
      <provide interface="at.bestsolution.framework.grid.component.XGridContentProviderProvider"/>
   </service>
</scr:component>
```