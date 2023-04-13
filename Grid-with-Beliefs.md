A version of the [Grid](https://github.com/Allegra-Cohen/grid) is now available that supports beliefs!  It is yet not part of the main branch yet, but is in the [gridBeliefs](https://github.com/Allegra-Cohen/grid/tree/gridBeliefs) branch.  If you already have a working installation of the grid, there are just a few extra steps necessary to work with beliefs, assuming that you have a beliefs file on hand. Just now there are only a few beliefs files handy.  Check with habitus team members to see how to get a copy.

![image](https://user-images.githubusercontent.com/8679738/231885317-c68b9f98-fa14-4e3b-8956-507348e4d5f0.png)

You'll need the new code:
```sh
git checkout gridBeliefs
```

If you've been running the grid without yet needing the glove embeddings, you may not have them and not know it.  They should be in the directory `process_files`.  https://github.com/Allegra-Cohen/grid/blob/gridBeliefs/README.md


Start `npm` in one terminal window:
```sh
cd habitus_ui_interface-main



