# numextension compilation issue

## distutils deprecation

If you get this error while running setup.py install or pip install because numpy is of newer version than 1.23.0

       /hpc/user_apps/czii/appion/myami/modules/numextension/setup.py:2: DeprecationWarning:
      
        "numpy.distutils" is deprecated since NumPy 1.23.0, as a result
        of the deprecation of `distutils` itself. It will be removed for
        Python >= 3.12. For older Python versions it will remain present.
        It is recommended to use "setuptools < 60.0" for those Python versions.
        For more details, see:
          https://numpy.org/devdocs/reference/distutils_status_migration.html


This solution works if you are using conda environment:

` conda install "setuptools <65"
`

## _numextension.so file not found after the module is compiled successfully.

You may get this error:

`   File "/opt/applications/myami/3.6/lib64/python3.9/site-packages/numextension/__init__.py", line 17, in <module>`
   `import _numextension`
   `ModuleNotFoundError: No module named '_numextension'`

because it is looking for _numextension.so inside numextension directory (instead numextension.cpython-39-x86_64-linux-gnu.so is created.

You can resolve this error by moving numextension.cpython-39-x86_64-linux-gnu.so from your installed location such as /lib/python3.9/site-packages/numextension-1.0.0-cpython-39-x86_64-linux-gnu.egg to /opt/applications/myami/3.6/lib64/python3.9/site-packages.
