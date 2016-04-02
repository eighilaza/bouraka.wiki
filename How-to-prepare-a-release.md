To package a release :
- Clone the repository
- Remove debug=True from bouraka-django/bouraka/settings.py
- Remove "apt-get install vim" from Dockerfile
- Delete the file backup-bouraka.sh
- Delete .git*
