# Conventions

All filters executed in the plugin start with "elasticsearch_", followed by the path to the class with "_" as a directory separator. If a filter exists to simply alter returned output of an API method, view the API documentation to determine what the return should look like. Otherwise, review the examples in this wiki document or take a look at the unit tests.

# Available List
* Config
    * elasticsearch_config_option($value, $name)
    * elasticsearch_config_score($value, $type, $name)
    * elasticsearch_config_ranges($value, $field)
    * elasticsearch_config_fields($value)
    * elasticsearch_config_facets($value)
    * elasticsearch_config_types($value)
    * elasticsearch_config_taxonomies($value)