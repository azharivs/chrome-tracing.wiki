In order to use XML file in TraceCompass, it needs to install features from the Trace Compass incubator, preferably a development snapshot of Trace Compass because the incubator feature might require the latest master to work correctly. 

To do this, you can click Help -> Install new software, then click ‘Add’ next to the software site text box. The URL for the incubator update site is "http://download.eclipse.org/tracecompass.incubator/master/repository". Select this update site and you will see the list of feature as well as a short description of each. Incubator features do not have release cycles, they will remain in incubation forever, so you should update them frequently, with the Help -> Check for Updates menu.

Also you have to enable vtid in lttng so that it works with XML views:

```lttng add-context -k -t tid -c CHANNEL_NAME```

```lttng add-context -u -t vtid -c CHANNEL_NAME```