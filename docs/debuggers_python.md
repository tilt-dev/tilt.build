---
title: Connecting Debuggers
description: "Debuggers are an invaluable part of many development workflows. This guide contains examples of how to make them work again in Kubernetes."
layout: docs
sidebar: guides
---

Debuggers are an invaluable part of many development workflows. When you're running your app(s) in Kubernetes, using debuggers suddenly gets much harder, but Tilt's port forwarding functionality makes it easy again.

In this guide, we'll walk you through an example of how to connect a Python
debugger to a container in a Tilt env. Debuggers in most languages use these patterns.

[This repository](https://github.com/tilt-dev/tilt-example-python/tree/master/debugger-examples) contains some examples of how to use various remote debuggers against Tilt. We'll examine the `remote-pdb` case in detail below (see [this directory](https://github.com/tilt-dev/tilt-example-python/tree/master/debugger-examples/remote-pdb)), but the bulk of these steps apply when setting up Tilt with _any_ remote debugger, and only the very end of this guide varies based on your choice of tool. 

## Debugging your project with Tilt and a remote debugger

### Set-up
To prepare your project for remote debugging, follow these steps:
1. Decide what port you'll expose the debugger on. This example uses `5555`.
2. Add your debugger of choice in [requirements.txt](https://github.com/tilt-dev/tilt-example-python/tree/master/debugger-examples/remote-pdb/requirements.txt).
3. Expose your chosen port as a `containerPort` in the [Kubernetes YAML](https://github.com/tilt-dev/tilt-example-python/tree/master/debugger-examples/remote-pdb/kubernetes.yaml) of the Deployment or Pod that you want to debug (in addition to any ports you're already exposing for normal development):
    ```yaml
    kind: Deployment
    ...
    spec:
        spec:
          containers:
            - name: example-python
              image: example-python-image
              ports:
                - containerPort: 8000  # the app itself
                - containerPort: 5555  # debugger
    ```
4. In the [Tiltfile](https://github.com/tilt-dev/tilt-example-python/tree/master/debugger-examples/remote-pdb/Tiltfile), tell Tilt to forward that port (again, in addition to any ports you're already forwarding for normal development):
    ```python
   k8s_resource('example-python', port_forwards=[
       8000,  # app
       5555,  # debugger
   ])
    ```

### You're ready to debug!
Congrats, now you can add breakpoints with your chosen debugger, and connect to it at your chosen port however is appropriate. For `remote-pdb`, the steps are as follows:
1. Insert the breakpoint. In the example repo, there's already a breakpoint inserted in [app.py](https://github.com/tilt-dev/tilt-example-python/tree/master/debugger-examples/remote-pdb/app.py):
    ```python
   from remote_pdb import RemotePdb
   RemotePdb('127.0.0.1', 5555).set_trace()
    ```
2. Trip the breakpoint you set. In the example repo, this means hitting `localhost:8000`. (You'll see the request hang---this is expected! It means that execution of your app paused at the breakpoint.)
3. Connect to your debugger. For `remote-pdb`, this means opening a TCP connection on 5555. We recommend using [Netcat](http://netcat.sourceforge.net/):
   ```
   nc 127.0.0.1 5555
   ```
   (The [remote-pdb guide](https://pypi.org/project/remote-pdb/) has some other connection options, if you prefer.)
4. Debug to your heart's content!

(If you'd prefer to access your debugger in a browser instead of in your terminal/via TCP connection, check out [our `web-pdb` example](https://github.com/tilt-dev/tilt-example-python/tree/master/debugger-examples/web-pdb/).)

#### Remember to wait for your debugger
Some debuggers start listening on their port as soon as the app starts, and you can connect immediately. With the approach described here, the debugger doesn't start until the first `set_trace` call, so don't try to connect until then, or you'll just see a bunch of errors.

When using `remote-pdb`, the log line that tells you that your debugger is active is:
> CRITICAL:root:RemotePdb session open at 127.0.0.1:5555, waiting for connection ...
> RemotePdb session open at 127.0.0.1:5555, waiting for connection ...

(See [this interactive snapshot](https://cloud.tilt.dev/snapshot/Aer7necLsNHx2TGFkfc=) for a closer look.)

## PyCharm and debugpy

PyCharm can attach to a Python process running in a Tilt-managed Kubernetes pod through `debugpy`. The example below uses port `5678`; replace the resource name and container path with the values from your app.

### Start Tilt from PyCharm

To keep `tilt up` in a named run configuration, open **Run | Edit Configurations**, add a **Shell Script** configuration, and set its script text to `tilt up`. Set the working directory to the directory containing your `Tiltfile`, and enable **Execute in the terminal** so Tilt can use the terminal interactively. You can also start `tilt up` from PyCharm's Terminal tool window.

### Start the app with debugpy

Add [debugpy](https://github.com/microsoft/debugpy) to the development dependencies in the image used by your Python resource. Start the app through debugpy, for example:

```shell
python -m debugpy --listen 0.0.0.0:5678 --wait-for-client app.py
```

Keep your existing application command after the debugpy options if you use a framework or a different entry point. `--wait-for-client` pauses startup until PyCharm connects; remove it when you want the app to start without waiting for a debugging session.

If your pod manifest declares container ports, add `5678` to its existing list:

```yaml
ports:
  - containerPort: 5678
```

Forward the debugger port from the resource in your `Tiltfile` (add the port to the existing `k8s_resource` call if it already has one):

```python
k8s_resource('example-python', port_forwards=[5678])
```

The example assumes the pod listens on port `5678` and Tilt forwards it to the same local port. This is for a development environment; do not enable the debug server in a production image or expose its port publicly.

### Attach the PyCharm debugger

1. In PyCharm, open **Run | Edit Configurations**, add an **Attach to DAP** configuration, and set its remote address to `127.0.0.1:5678`.
2. Add a path mapping from your local project directory to the directory containing the source inside the container (for example, `/app`). This lets PyCharm match container stack frames to files open in the IDE.
3. Start `tilt up`, then start the **Attach to DAP** configuration. If the app uses `--wait-for-client`, it continues after the debugger attaches. Set breakpoints in the mapped local files.

The Attach to DAP configuration connects to the process already running in the pod; it does not launch the app. For more details, see [PyCharm's Attach to DAP guide](https://www.jetbrains.com/help/pycharm/run-debug-configuration-attach-to-dap.html).

### Use a Python console with the pod's interpreter

PyCharm's Python Console runs with the interpreter selected for the project. PyCharm documents remote interpreters for SSH, Docker, Docker Compose, and WSL (on Windows), but it does not attach that console to an existing Tilt-managed Kubernetes pod. To start a separate interactive Python prompt in the running pod, use PyCharm's Terminal or another terminal:

```shell
kubectl exec -it deploy/example-python -- python
```

Replace `example-python` with your Deployment name. To inspect or evaluate code in the app process itself, use the debugger's **Evaluate Expression** while it is paused. See [PyCharm's Python Console guide](https://www.jetbrains.com/help/pycharm/console-python-console.html) for the interpreters supported by the IDE.

## Connecting Your Own Debugger

Tilt itself does not have any code for connecting to a particular debugger. None
of the examples in this guide use "magic" primitives.

Instead, Tilt provides a standardized API for coordinating any debugger with your dev environment.

Do you use a debugger that's not listed here?

Use [`local_resource`](/local_resource.html) to spin it up. 

Once you've got it running, consider packaging it up as [a Tilt
extension](/extensions.html) for others to use.

## Sample Code

- [Python Remote PDB](https://github.com/tilt-dev/tilt-example-python/tree/master/debugger-examples/remote-pdb)
- [Python Web PDB](https://github.com/tilt-dev/tilt-example-python/tree/master/debugger-examples/web-pdb)
- [NodeJS](https://github.com/tilt-dev/tilt-example-nodejs/blob/master/101-debugger/Tiltfile)
