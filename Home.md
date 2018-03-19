### Welcome to the NukaCola wiki!

### Notes

Running with gunicorn:
`/home/pi/miniconda/envs/NukaCola/bin/gunicorn -b 0.0.0.0:8000 --chdir /home/pi/SourceCode/NukaCola app:app -w 2 &`

Running with gunicorn on start up:
Add line to `/etc/rc.local` with above command
