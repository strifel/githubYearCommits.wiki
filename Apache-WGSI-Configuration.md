Its a bit tricky to configure Apache WGSI to work with githubYearCommits.

First you need your normal WGSI File. <br>
But is recommended to change the working directory, so that all paths to (e.g. database can be relative)<br>
`#! /usr/bin/python3`<br>
`import os`<br>
`import logging`<br>
`import sys`<br>
`logging.basicConfig(stream=sys.stderr)`<br>
`os.chdir('/path/to/githubYearCommits/')`<br>
`sys.path.insert(0, '/path/to/githubYearCommits/')`<br>
`from app import app as application`
<br>
But you need a few extra config steps in your virtualhost or .htaccess file.
After you set your WSGIScriptAlias, you have to tell WGSI to only use one instance (due to bad caching at the moment).<br>
`WSGIDaemonProcess someProcessGroupName processes=1 threads=1`<br>
`WSGIProcessGroup someProcessGroupName`<br>
The last thing you have to do is to allow the Authorization Header to pass. This is because githubYearCommits uses an own authorization "code" and do not use apaches (This is no security issue for your server/This is only authorization agains your githubYearCommits site)<br>
`WSGIPassAuthorization On`

You finished! Great!
Now it should work!
If not please write me an email.