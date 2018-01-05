*See also:* [SEP Mirror](https://github.com/inpho/aws-documentation/wiki/SEP-Mirror)

Once the SEP Mirror has finished running, topic models for each archive can be trained through use of the [`sep-corpus-builder`](https://github.com/inpho/sep-corpus-builder/).

1. Clone the repo: `git clone https://github.com/inpho/sep-corpus-builder/`
2. Run `python corpusbuilder.py` to generate copies of each unique version of the entries.
3. Run `python build.py SEASONYEAR` to generate a `data_SEASONYEAR` folder
4. Run `topicexplorer init data_SEASONYEAR` to generate the corpus file.