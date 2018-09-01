TODO

SimplePatchTool will check if all necessary files exist on the server and then verify that their sizes match with the VersionInfo before downloading them. For this to work, however, a *HEAD* request to the file's download url should return response code 200 (*OK*) and filesize should be stored in *Content-Length* header