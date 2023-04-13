A version of the [Grid](https://github.com/Allegra-Cohen/grid) is now available that supports beliefs!  It is yet not part of the main branch yet, but is in the [gridBeliefs](https://github.com/Allegra-Cohen/grid/tree/gridBeliefs) branch.  If you already have a working installation of the grid, there are just a few extra steps necessary to work with beliefs, assuming that you have a beliefs file on hand. Just now there are only a few available.  Check with habitus team members to see how to get a copy.

![image](https://user-images.githubusercontent.com/8679738/231885317-c68b9f98-fa14-4e3b-8956-507348e4d5f0.png)

You'll need the new code:
```sh
git checkout gridBeliefs
```

If you've been running the grid without yet needing the glove embeddings, you may not have them and not know it.  `glove.6B.300d.txt` should be in the directory `process_files`.  Follow [instructions](https://github.com/Allegra-Cohen/grid/blob/gridBeliefs/README.md) for obtaining the embeddings.  The file will be read with `gensim`.  Unfortunately, that library has changed some recently and either the embeddings file or the grid code may not match what you have.  In [requirements.pip](https://github.com/Allegra-Cohen/grid/blob/gridBeliefs/habitus_ui_interface-main/requirements.pip) `gensim` has just been updated to version 4.3.0.  Other versions may cause problems.

Start the Python code in one terminal window like normal:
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

The program will copy the beliefs file to the `process_files` directory as `beliefs.tsv`, calculate an embeddings value for each belief, and then write the vectors to `beliefs_vectors.txt`.

![image](https://user-images.githubusercontent.com/8679738/231894430-2e585984-1c4a-4e32-8f2e-17670333d803.png)

You should now have these three files in `process_files`, in addition to others:

![image](https://user-images.githubusercontent.com/8679738/231894624-1d9519a4-3e2a-4f94-ba43-c8f2b462a720.png)

Go back to the gallery and work with a grid such as the example provided.  Each time a sentence is clicked, both the context and the best-matching beliefs will be shown.  The text of the context sentence will be converted into a vector and then the 5 nearest belief vectors are found and the corresponding beliefs displayed.

![image](https://user-images.githubusercontent.com/8679738/231895078-63854f2e-a5aa-4e4f-bf4d-3459867155bf.png)

The beliefs only need to be updated if a different file of beliefs needs to be processed.  It does take some time to read the glove file before the first grid can be displayed.  That should only need to happen once per session.
