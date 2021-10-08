Uploading a file from our local computer to a remote location is a common scenario for IT professionals. With scp, we can accomplish this with a command like:

`$ scp path/to/local/file.ext user@remote-host:path/to/remote/file.ext`
This command will copy the local file file.ext to the specified path (after the colon) on the remote-host.

The user supplied in the command is the username. The username has to belong to a user of the remote machine.
The remote-host supplied is the domain name or the IP address of the remote machine we are trying to connect to.
We then specify where we want to copy the file to on the remote machine after the colon (:).

# Transferring a Remote File to a Local Destination
In a very similar fashion, we can copy a file from a remote computer to our local machine:

`$ scp user@remote-host:path/to/remote/file.ext path/to/local/file.ext`
This works essentially in the same way, except that the remote user, host, and path are now specified before the local path.

A prompt will still be displayed for the password belonging to the remote host's user account. But, when complete, you should have a new file in the folder you specified.

Let's have a look at transferring a file between two remote hosts.