<!-- default badges list -->
![](https://img.shields.io/endpoint?url=https://codecentral.devexpress.com/api/v1/VersionRange/400503150/26.1.5%2B)
[![](https://img.shields.io/badge/Open_in_DevExpress_Support_Center-FF7200?style=flat-square&logo=DevExpress&logoColor=white)](https://supportcenter.devexpress.com/ticket/details/T1032999)
[![](https://img.shields.io/badge/📖_How_to_use_DevExpress_Examples-e9f6fc?style=flat-square)](https://docs.devexpress.com/GeneralInformation/403183)
[![](https://img.shields.io/badge/💬_Leave_Feedback-feecdd?style=flat-square)](#does-this-example-address-your-development-requirementsobjectives)
<!-- default badges end -->
# ASP.NET Core BI Dashboard - Custom Item Gallery

This example contains source code for the most requested custom items you can use in your Web Dashboard application. Use these items as is or tailor them to your requirements. In this application, you can add custom items from the **Custom Items** group in the [Toolbox](https://docs.devexpress.com/Dashboard/117442/web-dashboard/ui-elements-and-customization/ui-elements/toolbox):

![Custom Items group in the Web Dashboard Toolbox](images/toolbox.png)

## Files to Review

* [SimpleTableItem.js](CS/AspNetCoreCustomItem/wwwroot/js/SimpleTableItem.js)
* [PolarChartItem.js](CS/AspNetCoreCustomItem/wwwroot/js/PolarChartItem.js)
* [ParameterItem.js](CS/AspNetCoreCustomItem/wwwroot/js/ParameterItem.js)
* [OnlineMapItem.js](CS/AspNetCoreCustomItem/wwwroot/js/OnlineMapItem.js)
* [WebPageItem.js](CS/AspNetCoreCustomItem/wwwroot/js/WebPageItem.js)
* [GanttItem.js](CS/AspNetCoreCustomItem/wwwroot/js/GanttItem.js)
* [HierarchicalTreeViewItem.js](CS/AspNetCoreCustomItem/wwwroot/js/HierarchicalTreeViewItem.js)
* [FunnelD3.js](CS/AspNetCoreCustomItem/wwwroot/js/FunnelD3.js)
* [_Layout.cshtml](CS/AspNetCoreCustomItem/Pages/_Layout.cshtml)

## Country Sales Dashboard

The dashboard displays product sales for the selected category. Use the _Country_ parameter to filter data by country. Select a category in the Polar Chart to display product sales for this category in the table.

This dashboard contains the following custom items:

### Simple Table

**View Script**: [SimpleTableItem.js](CS/AspNetCoreCustomItem/wwwroot/js/SimpleTableItem.js)

The **Simple Table** custom item displays measure/dimension values in an HTML table. You can use this item as a detail item along with the Master-Filtering feature. The item supports the following settings that you can configure in the Web Dashboard UI:

![Simple Table custom item and its Show Headers and Text Color options](images/simple-table-item.png)

- **Show Headers** - Specifies whether to display field headers in the table. The default value is `Auto`.
- **Text Color** - Specifies text color. The default value is `Dark`.

### Funnel D3 Chart Item

**View Script**: [FunnelD3.js](CS/AspNetCoreCustomItem/wwwroot/js/FunnelD3.js)

The **Funnel D3** custom item uses the third-party [d3-funnel](https://github.com/jakezatecky/d3-funnel/blob/master/README.md) JavaScript library to render a funnel chart. The item supports the following settings that you can configure in the Web Dashboard UI:

![Funnel D3 custom item and its Fill Type, Curved, Dynamic Height, and Pinch Count options](images/funnel-d3-item.png)

- **Fill Type** - Specifies whether the funnel chart has a solid or gradient fill. The default value is `Solid`.
- **Curved** - Specifies whether the funnel is curved. The default value is `No`.
- **Dynamic Height** - Specifies whether each block's height is proportional to its value. The default value is `Yes`.
- **Pinch Count** - Specifies how many blocks to pinch at the bottom to create a funnel "neck". The default value is `0`.

### Polar Chart Item

**View Script**: [PolarChartItem.js](CS/AspNetCoreCustomItem/wwwroot/js/PolarChartItem.js)

The **Polar Chart** custom item allows you to use the DevExtreme [dxPolarChart](https://js.devexpress.com/jquery/documentation/apireference/ui_components/dxpolarchart/) UI component in your dashboards. The item supports the following setting that you can configure in the Web Dashboard UI:

![Polar Chart custom item and its Display Labels option](images/polar-chart-item.png)

- **Display Labels** - Specifies whether to display point labels. This option is enabled by default.

### Parameter Item

**View Script**: [ParameterItem.js](CS/AspNetCoreCustomItem/wwwroot/js/ParameterItem.js)

The **Parameter** custom item renders the [Dashboard Parameters dialog](https://docs.devexpress.com/Dashboard/117571) content inside the dashboard layout and allows you to edit and submit parameter values. The item supports the following settings that you can configure in the Web Dashboard UI:

![Parameter custom item and its Show Headers, Show Parameter Name, and Automatic Updates options](images/parameter-item.png)

- **Show Headers** - Specifies whether to display headers in the parameter table. The default value is `On`.
- **Show Parameter Name** - Specifies whether to display the first column with parameter names. The default value is `On`.
- **Automatic Updates** - Specifies whether the item updates parameter values automatically. When this option is `On`, the item hides the **Submit** and **Reset** buttons. The default value is `Off`.

## Country Info Dashboard

The dashboard displays information from Wikipedia for the selected country.

This dashboard contains the following custom items:

### Online Map

**View Script**: [OnlineMapItem.js](CS/AspNetCoreCustomItem/wwwroot/js/OnlineMapItem.js)

The **Online Map** custom item allows you to place callouts on OpenStreetMap or Azure Maps using geographical coordinates. This item uses [dxMap](https://js.devexpress.com/jquery/documentation/apireference/ui_components/dxmap/) as an underlying UI component. The item supports the following settings that you can configure in the Web Dashboard UI:

![Online Map custom item with markers on OpenStreetMap and its Provider and Display Mode options](images/online-map-item.png)

- **Provider** - Specifies whether to display OpenStreetMap (default) or Azure Maps.
- **Type** - Specifies the map type: `RoadMap` (default), `Satellite`, or `Hybrid`. This option is available for the Azure provider.
- **Display Mode** - Specifies whether to display markers, routes, or both. The default value is `Markers`.

OpenStreetMap does not require an API key. To use Azure Maps, specify your Azure Maps API key in the [OnlineMapItem.js](CS/AspNetCoreCustomItem/wwwroot/js/OnlineMapItem.js#L205) file.

### Web Page

**View Script**: [WebPageItem.js](CS/AspNetCoreCustomItem/wwwroot/js/WebPageItem.js)

The **Web Page** custom item displays a single web page or a set of pages in an `<iframe>` element. You can use this item as a detail item along with the Master-Filtering feature. The item supports the following setting that you can configure in the Web Dashboard UI:

![Web Page custom item that displays a Wikipedia page and its URL option](images/web-page-item.png)

- **URL** - Specifies a web page URL. You can set a single page or a set of pages (for example, `https://en.m.wikipedia.org/wiki/{0}`, the default value). If you add a dimension and specify the `{0}` placeholder, the item replaces the placeholder with the current dimension value and displays the page located at this address.

## Tasks Dashboard

The dashboard displays tasks. Select a task in the Gantt item to display detailed information in the Grid.

This dashboard contains the following custom item:

### Gantt Item

**View Script**: [GanttItem.js](CS/AspNetCoreCustomItem/wwwroot/js/GanttItem.js)

The **Gantt** custom item displays the task flow and dependencies between tasks. This item uses [dxGantt](https://js.devexpress.com/jquery/documentation/apireference/ui_components/dxgantt/) as an underlying UI component.

![Gantt custom item with a task list and a timeline](images/gantt-item.png)

## Departments Dashboard

The dashboard displays departmental data. Use the custom Tree View item to filter detailed information in the Grid.

This dashboard contains the following custom item:

### Hierarchical Tree View

**View Script**: [HierarchicalTreeViewItem.js](CS/AspNetCoreCustomItem/wwwroot/js/HierarchicalTreeViewItem.js)

The **Hierarchical Tree View** custom item displays hierarchical data. This item uses [dxTreeView](https://js.devexpress.com/jquery/documentation/apireference/ui_components/dxtreeview/) as an underlying UI component.

![Hierarchical Tree View custom item that displays company departments](images/hierachical-tree-view.png)

## License

DevExpress distributes these extensions under the **MIT** license (free and open-source), but you can only use them with a commercial DevExpress Dashboard software product. You can [review the license terms](https://www.devexpress.com/Support/EULAs/NetComponents.xml) or [download a free trial version](https://go.devexpress.com/DevExpressDownload_UniversalTrial.aspx) of the Dashboard suite at [DevExpress.com](https://www.devexpress.com).

## Documentation

- [Create a Custom Item](https://docs.devexpress.com/Dashboard/117546/web-dashboard/ui-elements-and-customization/create-a-custom-item)
- [Install DevExpress Controls Using NuGet Packages](https://docs.devexpress.com/GeneralInformation/115912/installation/install-devexpress-controls-using-nuget-packages)

## More Examples

- [Dashboard for Angular - Custom Item Gallery](https://github.com/DevExpress-Examples/dashboard-angular-app-custom-item-gallery)
- [Dashboard for React - Custom Item Gallery](https://github.com/DevExpress-Examples/dashboard-react-app-custom-item-gallery)
- [Dashboard for React - Custom Item Tutorials](https://github.com/DevExpress-Examples/dashboard-react-app-custom-item-tutorials)
- [Dashboard for ASP.NET Core - Custom Item Tutorials](https://github.com/DevExpress-Examples/asp-net-core-dashboard-custom-item-tutorials)
- [Dashboard for WinForms - Custom Item Extensions](https://github.com/DevExpress-Examples/winforms-dashboard-custom-items-extension)
<!-- feedback -->
## Does This Example Address Your Development Requirements/Objectives?

[<img src="https://www.devexpress.com/support/examples/i/yes-button.svg"/>](https://www.devexpress.com/support/examples/survey.xml?utm_source=github&utm_campaign=asp-net-core-dashboard-custom-item-gallery&~~~was_helpful=yes) [<img src="https://www.devexpress.com/support/examples/i/no-button.svg"/>](https://www.devexpress.com/support/examples/survey.xml?utm_source=github&utm_campaign=asp-net-core-dashboard-custom-item-gallery&~~~was_helpful=no)

(you will be redirected to DevExpress.com to submit your response)
<!-- feedback end -->
