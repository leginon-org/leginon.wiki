# numextension compilation issue

You may get this error:

`  File "/opt/applications/myami/3.6/lib64/python3.9/site-packages/numextension/__init__.py", line 17, in <module>`
    `import _numextension`
`ModuleNotFoundError: No module named '_numextension'`

because it is looking for _numextension.so inside numextension directory (instead numextension.cpython-39-x86_64-linux-gnu.so is created.

You can resolve this error by moving numextension.cpython-39-x86_64-linux-gnu.so from your installed location such as /lib/python3.9/site-packages/numextension-1.0.0-cpython-39-x86_64-linux-gnu.egg to /opt/applications/myami/3.6/lib64/python3.9/site-packages.
