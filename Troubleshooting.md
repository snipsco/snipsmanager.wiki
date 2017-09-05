On this page, we list common issues you may encounter using the Snips Skills Manager, and suggested solutions and workarounds. If you have other issues, please [ping us on Slack](https://snipslabs.herokuapp.com/).

## ReSpeaker: Access Denied

If using a ReSpeaker microphone, running `snipsskills run` may cause the following error:

```sh
usb.core.USBError: [Errno 13] Access denied (insufficient permissions)
```

This is fixed simply by disconnecting and reconnecting the ReSpeaker from the USB port, and running `snipsskills run` again.

## Docker: Permission Denied

When running `snipsskills install`, the Snips Skills Manager attempts to install the Snips SDK Docker image if it is not already installed. The following error may occur:

```sh
docker: Got permission denied while trying to connect to the Docker daemon socket
```

Simply log out of your terminal session and log in again. This will refresh the user permissions for Docker.