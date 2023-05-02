A version of the [Grid](https://github.com/Allegra-Cohen/grid) is now available that supports beliefs!  It is yet not part of the main branch, but is in the [gridBeliefs](https://github.com/Allegra-Cohen/grid/tree/gridBeliefs) branch.  If you already have a working installation of the grid, itself a fairly complicated [procedure](https://github.com/Allegra-Cohen/grid/blob/main/README.md), there are just a few extra steps necessary to work with beliefs.  If you do not yet have the grid installed, you might want to first set up a virtual Python environment before installing it, because numerous Python packages will be installed and/or updated in the process.

The aforementioned complicated procedure does not include at least one and probably several Python dependencies, and installing them is the first of the extra steps.  All the known dependencies are recorded in `requirements.pip` and they can be installed with commands like `python -m pip install -r requirements.pip` or just `pip install -r requirements.pip` run from the directory containing the requirements file, so `habitus_ui_interface-main`.

Next you need a beliefs file.  A [collection](https://arizona.app.box.com/folder/203818128638) has been placed at Box.  They were created with different confidence levels and we're still deciding what the optimum value is.  You only need one of the files.  Remember where you put it, because it will need to be processed before use.

* senegal_hr_queries_beliefs_70conf_with_metadata.tsv
* senegal_hr_queries_beliefs_80conf_with_metadata.tsv
* senegal_hr_queries_beliefs_90conf_with_metadata.tsv
* senegal_hr_queries_beliefs_95conf_with_metadata.tsv
* senegal_hr_queries_beliefs_any_conf_with_metadata.tsv

You'll need the new code:
```sh
git pull
git checkout gridBeliefs
```

Although you can work with any grid corpus, the one we are most familiar with and the one most closely related to documents used to collect beliefs, is the collection about harvest in the Senegal River Valley.  The related [files](https://arizona.app.box.com/folder/203821133211) have also been placed at Box.  They need to be copied to the subdirectory `process_files`.

* cleaned_corpus
* cleaned_corpus_doc_distances_lem.npy
* cleaned_corpus_doc_vecs_lem.json
* cleaned_corpus.csv
* corpus.csv
* row_labels_harvest.csv

If you've been running the grid without yet needing the glove embeddings, you may not have them and not know it.  `glove.6B.300d.txt` should be in the directory `process_files`.  Follow [instructions](https://github.com/Allegra-Cohen/grid/blob/gridBeliefs/README.md) for obtaining the embeddings.  The file will be read with `gensim`.  Unfortunately, that library has changed some recently and either the embeddings file or the grid code may not match what you have.  In [requirements.pip](https://github.com/Allegra-Cohen/grid/blob/gridBeliefs/habitus_ui_interface-main/requirements.pip) `gensim` has just been updated to version 4.3.0.  Other versions may cause problems.

After all these prerequisites are in place, start the Python code in one terminal window like normal:
```sh
cd habitus_ui_interface-main
python3 -m uvicorn --reload main2:app
```

Start npm in a different terminal window:
```sh
cd habitus_ui_interface-main
cd frontend
npm start
```
In the browser you should see

![image](https://user-images.githubusercontent.com/8679738/231892832-6e57d7ba-5ba0-487a-9060-c07c07522f4c.png)

If no beliefs have previously been processed, you'll need to click on "Update beliefs", specify one of the beliefs files mentioned earlier, and click the "Ready!" button.
![image](https://user-images.githubusercontent.com/8679738/231893345-98f45377-68d2-4f96-a6f6-8626aaf53aa8.png)

The program will copy the beliefs file to the `process_files` directory as `beliefs.tsv`, calculate an embeddings value for each belief (hence the need for the glove file), and then write the vectors to `beliefs_vectors.txt`.

![image](https://user-images.githubusercontent.com/8679738/231894430-2e585984-1c4a-4e32-8f2e-17670333d803.png)

If everything worked out, beliefs are now available to the grid.  Back in the gallery, one could select the example grid and work with that.  However, the corpus for that grid is unrelated to that of the beliefs and the results may not be useful.  Instead, it would be better to create a grid from the documents of the experiment.  To do that, click on "Upload or update corpus" and in the blanks fill in `corpus.csv` and `row_labels_harvest.csv`.

![image](https://user-images.githubusercontent.com/8679738/232684607-6c2f3637-037b-42fe-b787-68aa73c62deb.png)

If that works out, after a some time, the grid should appear.  After a cell and a sentence have been selected, the beliefs should appear to the right of the context.

![image](https://user-images.githubusercontent.com/8679738/232685108-02e02d50-96c0-4ee4-87b8-3078bd1b6d32.png)

The beliefs only need to be updated when a different file of beliefs is to be used (e.g., a different one of the five so far provided).  Previously used beliefs in `process_files` will be overwritten when this happens.  It does take some time to read the glove file before the first grid can be displayed.  That should only need to happen once per session, either when the beliefs are updated, a new grid is created, or an existing grid is selected.
