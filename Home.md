#Jasper Reports in JDemetra+

This set of plugins provide advanced reports to JDemetra+. Reports can be designed with [Jaspersoft Studio](http://community.jaspersoft.com/project/jaspersoft-studio) standalone application or with the Netbeans plugin [iReport](http://plugins.netbeans.org/plugin/4425/ireport).

##Plugins structure
_Current version of the plugins needs the current development version of JDemetra+ (develop branch)_

###jasper-libs
Contains all needed libraries used by Jasper to generate the reports, pdf, svg images, ... This plugin has to be installed in order to allow the other ones to work properly. 

*NB : Unused libraries were excluded from the pom to reduce the plugin size*

###reporting-sa
Contains some reports regarding the **Seasonal Adjustment** processing.

###reporting-anomaly
Contains some reports regarding the **Anomaly Detection** of time series like the Check Last.

##Creating and generating a report

Please follow the [documentation](http://community.jaspersoft.com/documentation) on Jaspersoft's website to know how to get started with the designer and how to fill the report with your data.

![report-design](https://github.com/nbbrd/jdemetra-reporting/wiki/assets/report-design.png)

Once your design is created, you can generate your report with a code like the following one :
```java
    public boolean createReport(SaProcessing process) {
        if (!process.isEmpty()) {
            try {
                Map parameters = new HashMap();                
                JasperPrint jasperPrint;
                InputStream in = JasperSaWarningService.class.getClassLoader().getResourceAsStream("be/nbb/demetra/reporting/sa/warnings/SaWarningReport.jasper");
                jasperPrint = JasperFillManager.fillReport(in, parameters, new SaWarningsDataSource(process));
                JasperViewer.viewReport(jasperPrint, false);
            } catch (JRException ex) {
                Exceptions.printStackTrace(ex);
            }
            return true;
        } else {
            return false;
        }
    }
```
In this case, a custom datasource was chosen to fill the report. It uses a simple `SaProcessing` object. The custom datasource will make a mapping between the field names created in the report designer and the Java object (it implements a `JRDataSource`)
```java
	public class SaWarningsDataSource implements JRDataSource {
	
	    private final SaProcessing items;
	    private int counter = -1;
	
	    public SaWarningsDataSource(SaProcessing items) {
	        this.items = items;
	    }
	
	    @Override
	    public boolean next() throws JRException {
	        if (counter < items.size() - 1) {
	            counter++;
	            return true;
	        }
	        return false;
	    }
	
	    @Override
	    public Object getFieldValue(JRField jrf) throws JRException {
	        switch (jrf.getName()) {
	            case "Name":
	                return MultiLineNameUtil.join(items.get(counter).getTs().getName());
	            
                     // ... Omitted code ...

	            case "Svg":
	                return createSvg(items.get(counter).getTs());
	            default:
	                return "";
	        }
	    }
	
	    // ... Omitted code ...
	}
```
Corresponding fields in the editor :

![editor-fields](https://github.com/nbbrd/jdemetra-reporting/wiki/assets/fields.png)

###Usage example of a SVG chart in a report

See `SvgReport.java` in the test package to get the code.

We don't provide an image object to the report but the SVG generated string and the report will render it. The image element in the report will have an *Image Expression* like the following :

    net.sf.jasperreports.renderers.BatikRenderer.getInstanceFromText($F{Svg})

where `$F{Svg}` is the name of the field of the given datasource

####Example :
We create a dataset for the `JTimeSeriesChart`. We select few rendering options and we write the chart as a SVG xml structure :
```java
    private String createSvg(Ts ts) {
        try {
            TsXYDatasets.Builder rslt = TsXYDatasets.builder();
            rslt.add(ts.getName(), ts.getTsData());
            JTimeSeriesChart chart = new JTimeSeriesChart();
            chart.setSeriesRenderer(SeriesFunction.always(TimeSeriesChart.RendererType.SPLINE));
            chart.setColorSchemeSupport(SwingColorSchemeSupport.from(new LollipopColorScheme()));
            chart.setSize(555, 164);
            chart.setLegendVisibilityPredicate(SeriesPredicate.alwaysFalse());
            chart.doLayout();
            chart.setDataset(rslt.build());
            
            // Generate SVG string
            ByteArrayOutputStream os = new ByteArrayOutputStream();
            chart.writeImage("image/svg+xml", os);
            return new String(os.toByteArray(), "UTF-8");
        } catch (UnsupportedEncodingException ex) {
            Exceptions.printStackTrace(ex);
        } catch (IOException ex) {
            Exceptions.printStackTrace(ex);
        }
        return "";
    }
```
After generating the report and showing the viewer in Java code, you'll see your completed report :

![report](https://github.com/nbbrd/jdemetra-reporting/wiki/assets/report.png)