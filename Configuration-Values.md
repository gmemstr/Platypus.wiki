All configuration values go into their respective json files - master configuration in the top level `config.json`, and slave configuration goes into `Scripts/aor_config.json`.

## Master configuration 

| Key | Default Value | What is |
| --- | ------------- | ------- |
| enable_slackbot | false | Enable automated Slack reports |
| enable_webserver | true | Enable web frontend and API | 
| webserver_port | 8080 | Port for webserver to run on |
| slack_api_key | | [API key for Slack posting](https://github.com/slackapi/python-slackclient) |
| admin_username | admin | Username for admin interface |
| admin_password | | Password for admin interface |
| sql_user | root | SQL database username |
| sql_pass | | SQL database password |
| sql_host | localhost | SQL database host |
| sql_db | server | SQL data table |


## Node configuration

| Key | Default Value | What is |
| --- | ------------- | ------- |
| uuid |  | Auto-generated node unique identifier |
| masterkey | | "API" key for authentication with master server |
| master_url | | URL or IP for the master server |
| interval | 5 | Delay between sending usage statistics |
