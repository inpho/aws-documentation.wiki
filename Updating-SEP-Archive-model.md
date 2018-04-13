To update the SEP models, we will use the [sep-corpus-builder](https://github.com/inpho/sep-corpus-builder) package.

This is installed on inphosite@inphoproject.org.

```
cd ~inphosite/sep-corpus-builder
python corpusbuilder.py
python build.py spr2018
```

This will create a directory `data_spr2018`. Verify that the document counts match with what you expect:
```
ls data_spr2018 | wc
```

Next we need to train the models.

# Training the model
TODO: Implement model training script on the `mining` EC2 instance.

Extract the corpus to a zip file:
```
zip -r data_spr2018.zip data_spr2018
```

```
topicexplorer init --name "Stanford Encyclopedia of Philosophy (Spring 2018)" data_spr2018 sep.ini
topicexplorer prep sep --low-percent 5 --min-word-len 3 --high-percent 45 --lang en
topicexplorer train sep.ini -p 4 -k 20 40 60 80 100 120 --iter 500
```