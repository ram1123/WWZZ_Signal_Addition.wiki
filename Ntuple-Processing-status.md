# With 10 good jets for main as well as systematics

|Year   |Sample         | Status    | Output Path   | Command |
|---    |---            |---        |---            |--       |
|2016   | LO WW         | Done      |  `/eos/user/r/rasharma/post_doc_ihep/double-higgs/ntuples/January_2021_Production/2016/Signal/FHWW_LO_2016_noPdfWeight/`             |
|       | LO ZZ         | Done      |   `/eos/user/r/rasharma/post_doc_ihep/double-higgs/ntuples/January_2021_Production/2016/Signal/FHZZ_LO_2016_noPdfWeight/`            |
|       | NLO WW        | Done      | `/eos/user/r/rasharma/post_doc_ihep/double-higgs/ntuples/January_2021_Production/2016/Signal/FHWW_NLO_2016`              |
|       | NLO ZZ        | Done      | `/eos/user/r/rasharma/post_doc_ihep/double-higgs/ntuples/January_2021_Production/2016/Signal/FHZZ_NLO_2016`              |
|       | Single Higgs  | Running   | `/eos/user/r/rasharma/post_doc_ihep/double-higgs/ntuples/January_2021_Production/2016/Single_H_2016/`              |
|       | Data          | Done      | `/eos/user/r/rasharma/post_doc_ihep/double-higgs/ntuples/January_2021_Production/2016/Data_Trees_2016`              |
|       | Backgrounds   | Running   | `/eos/user/r/rasharma/post_doc_ihep/double-higgs/ntuples/January_2021_Production/2016/Backgrounds_2016v2/`              |
|2017   | LO WW         | Running   |               |
|       | LO ZZ         | Done      |   `/eos/user/l/lipe/ntuple/2017/Signal/FHZZ_LO_2017_Hadded`            |
|       | NLO WW        |           |               |
|       | NLO ZZ        |           |               |
|       | Single Higgs  |           |               |
|       | Data          |           |               |
|2018   | LO WW         | Done      |  `/eos/user/r/rasharma/post_doc_ihep/double-higgs/ntuples/January_2021_Production/2018/Signal/FHWW_LO_2018_Hadded`             |
|       | LO ZZ         | Done      |  `/eos/user/r/rasharma/post_doc_ihep/double-higgs/ntuples/January_2021_Production/2018/Signal/FHZZ_LO_2018_Hadded`             |
|       | NLO WW        | Running          |               |
|       | NLO ZZ        | Running          |               |
|       | Single Higgs  | Not Submitted correctly, need to cancel and resubmit again          |               |
|       | Data          | Running          | `/eos/user/r/rasharma/post_doc_ihep/double-higgs/ntuples/January_2021_Production/2018/Data_Trees_2018/`              | `fggRunJobs.py --load Taggers/test/HHWWgg/January_2021_Production/2018/Data/HHWWgg_Data_All_2018.json   -D -P -n 500 -d Data_Trees_2018 --stage-to=/eos/user/r/rasharma/post_doc_ihep/double-higgs/ntuples/January_2021_Production/2018/Data_Trees_2018/ -x cmsRun Systematics/test/workspaceStd.py maxEvents=-1 -q tomorrow --no-use-tarball --no-copy-proxy metaConditions=$CMSSW_BASE/src/flashgg/MetaData/data/MetaConditions/Era2018_RR-17Sep2018_v1-HHWWgg.json doHHWWggTag=1 HHWWggTagsOnly=1 doSystematics=1 dumpTrees=1 dumpWorkspace=0 doHHWWggTagCutFlow=1 saveHHWWggFinalStateVars=1 copyInputMicroAOD=1`
