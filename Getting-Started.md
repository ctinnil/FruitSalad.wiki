## Some helpful remarks to get you started 

* You may encounter difficulties in viewing the .ipynb files. This issue is well known in the Github community ( [#reference](https://github.com/jupyter/notebook/issues/3035) ).

To be sure, here is a workaround. All you need to do is visit [nbviewer](https://nbviewer.jupyter.org/) and pass the desired notebook link to inspect it quickly and effortlessly. 

* As you have probably noticed by now, I used [Google Colab]( https://colab.research.google.com/) to conduct my POC. To get your own training data and monitor for future attacks, you need to connect the Colab notebook to a locally hosted Jupyter Server. I have used Kali Linux as my based system due to its built-in variety of tools. Find below full specs and integration workflow.

1. Run the following commands:
```zsh
python3 -m pip install jupyterlab jupyter_http_over_ws
jupyter serverextension enable --py jupyter_http_over_ws
jupyter notebook  --NotebookApp.allow_origin='https://colab.research.google.com'   --port=8888   --NotebookApp.port_retries=0
```
2. Now go to Colab, click the "Connect" button, select "Connect to local runtime", and enter the URL yelled by the last command from the previous batch.

