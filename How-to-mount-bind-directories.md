# Additional information:
To enable mount bind on the files and directories, one needs to run the docker container as SYS_ADMIN. To do this execute below command from cmd:

`docker run --cap-add SYS_ADMIN -p 22:22 -d emberstack/sftp --name sftp -v /host/sftp.json:/app/config/sftp.json:ro -v /host/demo:/home/demo/sftp`

# Apply mount bind for real time folder sync
`mount -rbind source_folder target_folder`

by default UID 1000 user is created. sys admin needs to change the ownership of the folder created by a `root` user

# Change ownership

`chown -R 1000`

# Remove mount and folder
1. unmount bind folder: `unmount target_folder`
2. delete target folder: `rm -rf target_folder`