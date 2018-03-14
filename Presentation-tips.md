## Connect jupyter notebook
`screen` allows for keeping a process running after closing terminal.

1.  `ssh -L 8888:localhost:8888 {user}@{VM public ip address}`
2.  `screen`
3.  `jupyter notebook --no-browser`
4.  `clt + a, d` to detach from screen
5.  `screen -r` to resume
6.  In browser go to [Jupyter Notebook](http://localhost:8888) might need the given token in the terminal
7.  In the `/run/logs` folder run `tail -f logger_tourney.log` to see game play

### Errors
If there is an issue saying v4 nbformat onwards and notebooks don't open `An unknown error occurred while loading this notebook. This version can load notebook formats v4 or earlier. See the server log for details.`

This seemed to work `cd $(jupyter --data-dir) mv nbsignatures.db nbsignatures.db.bak`
It was actually caused by lack of disk space some sql.lite related issue.