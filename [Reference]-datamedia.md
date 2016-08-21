There are different layout versions. The version used is stored in /data/.layout_version
* **0:** user data is stored in /data/media directly, all users have access to it
* **1:**

# migration
## 0
* rename /media to /media.tmp
* create /media
* move /media.tmp to /media/0
* create /media/<user_id> for all existing users

if the process gets aborted you'll have a empty /media/0 directory but you'll still have /media.tmp which you can manually backup/move.