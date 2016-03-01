### Show Dashboard

##### Request URI:

`GET /dashboards/[PATH/]NAME`

##### Details:

Returns an HTML page displaying the dashboard.

### Upload Notebook

##### Request URI:

`POST /_api/notebooks/[PATH/]NAME`

##### Details:

`NAME` will be the new dashboard's public name. `PATH` is optional. The uploaded dashboard is accessible at `/dashboards/[PATH/]NAME`.

If the server is configured with an authentication token, provide the token in the "Authorization" header:

    Authorization: token 1234567890abcdef

To send the dashboard data, use a "form data" request with a field named "file" set to either a Jupyter Notebook file (`*.ipynb`) or a bundled dashboard file (`*.zip`).

A bundled dashboard is a ZIP archive containing an `index.ipynb` notebook file along with any resources the notebook requires. For example:

    bundle.zip:
        index.ipynb
        stylesheet.css
        image.jpg
        urth_components/