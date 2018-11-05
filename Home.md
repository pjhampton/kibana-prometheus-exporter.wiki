# Kibana-Prometheus Exporter

This project was born out of a project in the basement of a global investment bank on a front-office trading application. We used Prometheus for all the monitoring and everything in our infrastructure stack had an exporter except Logstash and Kibana. It didn't feel right leaving Kibana out of the party so this project was... hacked together, to be candid. Although it's (still) rough around the edges, it's now used by big and small projects in all sorts of cool organizations 🤘🚀 

The exporter really is simple. But it would be wrong to assume that all the metrics make sense at first glance.  This document aims to give a concise overview of the metrics exported by this Kibana plugin.

## Metrics

#### Plugin Status Metrics

The plugins statuses should show up on every kibana exporter. However, depending on your version more plugins may appear. Kibana plugins can be in 1 of 3 states which the Prometheus exporter represents numerically as 1, 0.5 or 0:

  - Green (1)
  - Yellow (0.5)
  - Red (0)

`kibana_plugin_kibana 1`
`kibana_plugin_elasticsearch 1`
`kibana_plugin_xpack_main 1`
`kibana_plugin_searchprofiler 1`
`kibana_plugin_ml 1`
`kibana_plugin_tilemap 1`
`kibana_plugin_watcher 1`
`kibana_plugin_license_management 1`
`kibana_plugin_index_management 1`
`kibana_plugin_timelion 1`
`kibana_plugin_graph 1`
`kibana_plugin_monitoring 1`
`kibana_plugin_security 1`
`kibana_plugin_grokdebugger 1`
`kibana_plugin_dashboard_mode 1`
`kibana_plugin_logstash 1`
`kibana_plugin_apm 1`
`kibana_plugin_console 1`
`kibana_plugin_console_extensions 1`
`kibana_plugin_notifications 1`
`kibana_plugin_kibana_prometheus_exporter 1`
`kibana_plugin_metrics 1`
`kibana_plugin_reporting 1`