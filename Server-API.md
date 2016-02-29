### Show Dashboard

`GET /dashboards/[PATH/]NAME`

Returns an HTML page displaying the dashboard.

### Upload Notebook

`POST /_api/notebooks/[PATH/]NAME`

`NAME` will be the new dashboard's public name. `PATH` is optional. The uploaded dashboard is accessible at `/dashboards/[PATH/]NAME`.

If the server is configured with an authentication token, provide the token in the "Authorization" header.

> TODO: FORM_DATA with "File" field containing the the uploaded file

> TODO: Uploaded file can be a notebook file or a bundled dashboard file