[Python tutorial for CRF #1](http://www.albertauyeung.com/post/python-sequence-labelling-with-crf/)

[Python tutorial for CRF #2](https://sklearn-crfsuite.readthedocs.io/en/latest/tutorial.html#let-s-use-conll-2002-data-to-build-a-ner-system)

login to Jupyter in a Docker with 
```console
jupyter notebook --ip=0.0.0.0 --port=8080
```

Running the container

```console
docker run -d -p 5901:5901 -p 6901:6901 neras_v0
```

Connecting via 
```console
vncviewer
```