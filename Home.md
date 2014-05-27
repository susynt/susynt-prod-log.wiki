##### Table of Contents
- [Todo](#Todo)
- [n0154](#n0154)
- [n0152](#n0152)
- [n0150](#n0150)
- [n0149](#n0149)
- [n0145](#n0145)
- [n0144](#n0144)
- [n0143](#n0143)
- [n0142](#n0142)
- [n0140](#n0140)
- [n0139](#n0139)
- [n0135](#n0135)


# Todo:
- split intro page into one page per production
- add summary table
- in the per-production page, add link to dash-db monitoring [done]
- commit to repo file with counts, so that we get diffs for free [done]

# Productions 2014

## n0154

Processing all samples with a number of improvements and bugfixes.
Now using
[SusyNtuple-00-01-11](https://github.com/gerbaudo/SusyNtuple/releases/tag/SusyNtuple-00-01-11),
[SusyCommon-00-01-06](https://github.com/gerbaudo/SusyCommon/releases/tag/SusyCommon-00-01-06),
[MultiLep-01-06-08](https://svnweb.cern.ch/trac/atlasphys/browser/Physics/SUSY/Analyses/WeakProduction/MultiLep/tags/MultiLep-01-06-08),
[SUSYTools-00-03-21](https://svnweb.cern.ch/trac/atlasoff/browser/PhysicsAnalysis/SUSYPhys/SUSYTools/tags/SUSYTools-00-03-21)

Monitoring links:
[data](https://dashb-atlas-task.cern.ch/templates/task-analysis/#user=DavideGerbaudo&refresh=0&table=Mains&p=1&records=200&sorting%5B%5D=2&sorting%5B%5D=asc&activemenu=2&pattern=user.gerbaudo.group*n0154*&task=&from=&till=&timerange=lastMonth),
[simulation](https://dashb-atlas-task.cern.ch/templates/task-analysis/#user=DavideGerbaudo&refresh=0&table=Mains&p=1&records=200&sorting%5B%5D=2&sorting%5B%5D=asc&activemenu=2&pattern=user.gerbaudo.mc*n0154*&task=&from=&till=&timerange=lastMonth)

```
# running from lxplus:~gerbaudo/work/public/susy/n0154
./submit.py data --contTau --filterTrig --nickname gerbaudo -t n0154 -f data12_Egamma.txt data12_Muons.txt
./submit.py mc --saveTruth --contTau --filterTrig --nickname gerbaudo -t n0154 -f Herwig_VV.txt # test mc
./submit.py mc --saveTruth --contTau --nickname gerbaudo -t n0154 -f AcerMCPythia_McAtNloJimmy_singleTop.txt AlpgenPythia_V.txt MadGraphPythia_VVV.txt MadGraphPythia_tZ.txt MadGraphPythia_ttbarV.txt PowhegPythia_VV.txt PowhegPythia_ttbar.txt Sherpa_VV.txt Sherpa_VVV.txt
./submit.py mc --saveTruth --contTau --nickname gerbaudo -t n0154 -f McAtNloJimmy_ttbar.txt
./submit.py mc --saveTruth --contTau --nickname gerbaudo -t n0154 -f Pythia_H125.txt
```

```
./submit.py mc --saveTruth --filterOff --contTau --nickname gerbaudo -t n0154 -f p1512/pMSSM_DGnoSL_TB10_2L.txt  p1512/simplifiedModel_wA_WH_notauhad.txt
```

# Productions 2013

## n0152

Processing the new Alpgen Z+jets. This is in fact n0150,
with a patched `HforToolD3PD.cxx` from SUSYTools to account
for [this bugfix](https://svnweb.cern.ch/trac/atlasoff/changeset?new=576829@PhysicsAnalysis/SUSYPhys/SUSYTools/trunk/Root/HforToolD3PD.cxx&old=572374@PhysicsAnalysis/SUSYPhys/SUSYTools/trunk/Root/HforToolD3PD.cxx)
[Monitoring link](https://dashb-atlas-task.cern.ch/templates/task-analysis/#user=default&refresh=0&table=Mains&p=1&records=200&activemenu=1&pattern=user.gerbaudo.mc*AlpgenPythia_P2011C_Z*n0152/&task=&from=&till=&timerange=lastMonth) and submission details: from `lxplus:~gerbaudo~work/public/susy/prod_n0150`

```
svn export -r576829 svn+ssh://svn.cern.ch/reps/atlasoff/PhysicsAnalysis/SUSYPhys/SUSYTools/trunk/Root/HforToolD3PD.cxx SUSYTools/Root/HforToolD3PD.cxx
rc compile
cd ../subm_n0150
svn update
./create_tarball.sh
./submit.py mc --saveTruth --contTau --nickname gerbaudo -t n0152 -f AlpgenPythia_V.txt -p LeptonFilter
```

## n0150

### low-pt heavy flavor
```sh
./submit.py mc --saveTruth --contTau --nickname gerbaudo -t n0150 -f Pythia_HFQCD_lowpt.txt

$ cat Pythia_HFQCD_lowpt.txt # no xsec in ami?
mc12_8TeV.129134.Pythia8B_AU2_CTEQ6L1_bbTomu15.merge.NTUP_SUSY.e1493_s1499_s1504_r3658_r3549_p1512/     4998088
mc12_8TeV.129135.Pythia8B_AU2_CTEQ6L1_bbToe15.merge.NTUP_SUSY.e1493_s1499_s1504_r3658_r3549_p1512/      4999692
mc12_8TeV.129138.Pythia8B_AU2_CTEQ6L1_bbTomu10mu10.merge.NTUP_SUSY.e1493_s1499_s1504_r3658_r3549_p1512/ 4998590
```
### ttbar with parent pdg
For Daniel's study

```sh
./submit.py mc --saveTruth --contTau --nickname gerbaudo -t n0150dev1 -f ttbar.txt
```

### New samples
Several new samples, probably needed for WH systematics (see thread "few Q on MC sample n0150")

```sh
./submit.py mc --saveTruth --contTau --nickname gerbaudo -t n0150 -f PowhegPythia_st.txt # single top AF2
./submit.py mc --saveTruth --contTau --nickname gerbaudo -t n0150 -f Sherpa_VV.txt -p 147192 
./submit.py mc --saveTruth --contTau --nickname gerbaudo -t n0150 -f Sherpa_VV.txt -p MassiveCB
./submit.py mc --saveTruth --contTau --nickname gerbaudo -t n0150 -f aMcAtNlo_VV.txt
./submit.py mc --saveTruth --contTau --nickname gerbaudo -t n0150 -f MadGraphPythia_tZ.txt
./submit.py mc --saveTruth --contTau --nickname gerbaudo -t n0150 -f AcerMCPythia_McAtNloJimmy_singleTop.txt -p 110101
```
### New samples powheg diboson from Steve

See
[changeset 349079](https://svnweb.cern.ch/trac/atlasinst/changeset/349079/Institutes/UCIrvine)
and 
[changeset 348986](https://svnweb.cern.ch/trac/atlasinst/changeset/348986/Institutes/UCIrvine)

```
./submit.py mc --saveTruth --contTau --nickname gerbaudo -t n0150 -f new_samples_powheg.txt
```

### New samples suggested by Serhan

currently in `latest_ZVmassive_Jan.txt`, need to commit to svn. Monitoring [link ggH](https://dashb-atlas-task.cern.ch/templates/task-analysis/#user=DavideGerbaudo&refresh=0&table=Mains&p=1&records=200&activemenu=1&pattern=user.gerbaudo.mc12_8TeV.1615*_n0150/&task=&from=&till=&timerange=lastWeek) and [link massiveCB](https://dashb-atlas-task.cern.ch/templates/task-analysis/#user=DavideGerbaudo&refresh=0&table=Mains&p=1&records=200&activemenu=1&pattern=user.gerbaudo.mc12_8TeV.1835*_n0150/&task=&from=&till=&timerange=lastWeek)

    asetup AtlasProduction,17.2.9.1,slc5,setup,here
    localSetupPandaClient
    ./submit.py mc --saveTruth --contTau --nickname gerbaudo -t n0150 -f latest_ZVmassive_Jan.txt

### General fixing
diff [n0150-vs-n0145](https://github.com/gerbaudo/susynt-prod-log/compare/n0145...n0150)
fixing
- data all ok within few percent
- some mc samples have increased stats
- WenuNp* -> 1076* part missing on disk, but all green, retry 107692, and a few remaining 107*
- check and fix 126*, 129*, 14*, 16*, 17*, 200*
- re-submitting missing 17653*.Herwigpp_simplifiedModel
- some samples appear twice? eg. 126941, 126951...follow up and clean up

__Note to self(1)__: this production `n0150` had some issues related to SLC5 vs. SLC6 nodes.
One library is now required that is missing on many nodes for SLC5-compat. The library
is `z`, now required here:

    diff ../prod_n0145/MuonEfficiencyCorrections/cmt/Makefile.RootCore
    ../prod_n0150/MuonEfficiencyCorrections/cmt/Makefile.RootCore
    3c3
    < PACKAGE_LDFLAGS  =
    ---
    > PACKAGE_LDFLAGS  = -lz

Steve says he always uses `17.2.9.1` when submitting jobs (which is different from
the `17.3.4.6` used in `MultiLep/installscripts/install_script.sh`), but only `17.2.10.6`
is available for `x86_64-slc5-gcc43-opt`, see
[release status](http://atlas-computing.web.cern.ch/atlas-computing/projects/releases/status/)
Checked that `17.2.9.1` and `17.2.10.6` use the same version of ROOT (5.30/05).
The fix was to resubmit the failing jobs with the options below, overriding the
`--athenaTag=17.2.9.1` that's in `submit.py`:

    for x in [] :
     retry(x,retryBuild=True, newSite=True , newOpts={'athenaTag':'17.2.10.6','cmtConfig':'x86_64-slc5-gcc43-opt'})

__Note to self(2)__: we actually don't need to setup the whole athena shebang.
We just need root, which one can set up either
locally with `localSetupROOT 5.30.06-x86_64-slc5-gcc4.3`
or on the grid with `prun --rootVer=5.30/06 --cmtConfig=x86_64-slc5-gcc43-opt`.
Incidentally, `x86_64` seems to be 1.5x faster.
## n0149 (aborted)

monitoring [data](https://dashb-atlas-task.cern.ch/templates/task-analysis/#user=DavideGerbaudo&refresh=0&table=Mains&p=1&records=200&activemenu=1&pattern=user.gerbaudo.group*n0149/&task=&from=&till=&timerange=lastMonth)
[mc](https://dashb-atlas-task.cern.ch/templates/task-analysis/#user=DavideGerbaudo&refresh=0&table=Mains&p=1&records=200&activemenu=1&pattern=user.gerbaudo.mc*n0149/&task=&from=&till=&timerange=lastMonth)

      ./submit.py data --contTau --nickname gerbaudo -t n0149 -f data_to_run.list
      ./submit.py mc --saveTruth --contTau --nickname gerbaudo -t n0149 -f mc12_to_run.list

## n0145

### n0145 compressed signal

Samples suggested by Serhan (see email 2013-01-23).
[monitoring](https://dashb-atlas-task.cern.ch/templates/task-analysis/#user=DavideGerbaudo&refresh=0&table=Mains&p=1&records=200&activemenu=1&pattern=user.gerbaudo.mc12_8TeV.179*.Herwigpp_sM_wA_slep_C1N2_*_2L.SusyNt.e2118_s1499_s1504_r3658_r3549_p1512_n0145/&task=&from=&till=&timerange=lastWeek)


      ./submit.py mc --saveTruth --contTau --nickname gerbaudo -f p1512/simplifiedModel_wA_slep_compressed.txt -t n0145

Done, copied on T3.

### n0145dev4 WZ truth

Save truth for WZ
[monitoring](https://dashb-atlas-task.cern.ch/templates/task-analysis/#user=DavideGerbaudo&refresh=0&table=Mains&p=1&records=200&activemenu=1&pattern=user.gerbaudo.mc12_8TeV.126893.Sherpa_CT10_lllnu_WZ.SusyNt.e1434_s1499_s1504_r3658_r3549_p1512_n0145dev4/&task=&from=&till=&timerange=lastWeek)

      ./submit.py mc --saveTruth --contTau --nickname gerbaudo -f Sherpa_VV.txt -p 126893.Sherpa_CT10_lllnu_WZ -t n0145dev4 --saveTruth

### n0145 dev tests

Fix ttbar truth (needed for mu close-by jet), now save also b. Resubmit, with [patch](https://svnweb.cern.ch/trac/atlasinst/changeset/339758/Institutes/UCIrvine/SUSYAnalysis/SusyNtuple/trunk) and with lower min muon pt (6GeV --> 3GeV)
[monitoring link](https://dashb-atlas-task.cern.ch/templates/task-analysis/#user=DavideGerbaudo&refresh=0&table=Mains&p=1&records=200&activemenu=1&pattern=user.gerbaudo.mc12_8TeV.105200*_n0145dev3/&task=&from=&till=&timerange=lastWeek)

      ./submit.py mc --saveTruth --contTau --nickname gerbaudo -f McAtNloJimmy_ttbar.txt -t n0145dev3

### n0145 dev tests `etcone20`

Testing with ttbar one more code development: addition of `etcone20`, see changeset for [SusyNtuple](https://svnweb.cern.ch/trac/atlasinst/changeset/339503/Institutes/UCIrvine/SUSYAnalysis/SusyNtuple) and for [SusyCommon](https://svnweb.cern.ch/trac/atlasinst/changeset/339504/Institutes/UCIrvine/SUSYAnalysis/SusyCommon/trunk); 
[monitoring link](https://dashb-atlas-task.cern.ch/templates/task-analysis/#user=DavideGerbaudo&refresh=0&table=Mains&p=1&records=200&activemenu=1&pattern=user.gerbaudo.mc12_8TeV.105200*_n0145dev2/&task=&from=&till=&timerange=lastWeek)

      ./submit.py mc --saveTruth --contTau --nickname gerbaudo -f McAtNloJimmy_ttbar.txt -t n0145dev2
http://atlas-computing.web.cern.ch/atlas-computing/projects/releases/status/
### n0145 Meade's sample for Serhan

Run job for `164448`, done and copied to t3.
[monitorinig link](https://dashb-atlas-task.cern.ch/templates/task-analysis/#user=DavideGerbaudo&refresh=0&table=Mains&p=1&records=200&activemenu=1&pattern=user.gerbaudo.mc12_8TeV.164448.Herwigpp_UEEE3_CTEQ6L1_DG_MeadePoint_M1M2MU_160_250_133.SusyNt.e1721_a188_a171_r3549_p1512_n0145/&task=&from=&till=&timerange=lastWeek)
Fix `is_susy` bug [changeset](https://svnweb.cern.ch/trac/atlasinst/changeset/338614/Institutes/UCIrvine/SUSYAnalysis/SusyCommon/trunk) and resubmit [monitoring link](https://dashb-atlas-task.cern.ch/templates/task-analysis/#user=DavideGerbaudo&refresh=0&table=Mains&p=1&records=200&activemenu=1&pattern=user.gerbaudo.mc12_8TeV.164448.Herwigpp_UEEE3_CTEQ6L1_DG_MeadePoint_M1M2MU_160_250_133.SusyNt.e1721_a188_a171_r3549_p1512_n0145a/&task=&from=&till=&timerange=lastWeek):

      ./submit.py mc --saveTruth --contTau --nickname gerbaudo -f p1512/meade_DG.txt -t n0145a

### n0145 dev tests

Testing with ttbar two code developments: (1) ttbar truth info (2) lowering the min muon pt (6GeV --> 3GeV)
[monitoring link](https://dashb-atlas-task.cern.ch/templates/task-analysis/#user=DavideGerbaudo&refresh=0&table=Mains&p=1&records=200&activemenu=1&pattern=user.gerbaudo.mc12_8TeV.105200*_n0145dev1/&task=&from=&till=&timerange=lastWeek)

      ./submit.py mc --saveTruth --contTau --nickname gerbaudo -f McAtNloJimmy_ttbar.txt -t n0145dev1

### n0145 new WH signals

From `workarea/SusyNt/subm_n0145`:

D3PD samples gradually becoming available. Jobs being submitted, some completed.
[monitoring link](https://dashb-atlas-task.cern.ch/templates/task-analysis/#user=DavideGerbaudo&refresh=0&table=Mains&p=1&records=200&activemenu=1&pattern=user.gerbaudo.mc12*wA_noslep_notauhad_WH*p1512*n0145/&task=&from=&till=&timerange=lastWeek)

      for X in 177514 177513 177517 ; do ./submit.py susy --saveTruth --filterOff --nickname gerbaudo -t n0145 -f p1512/simplifiedModel_wA_WH_notauhad.txt -p ${X}; done

### n0145a signals

Fix the missing `cut++` for the susy propagator counter.

    ./submit.py susy --saveTruth --filterOff --nickname gerbaudo -t n0145a -f p1512/simplifiedModel_wC_slep.txt
Jobs done, [monitoring
link](https://dashb-atlas-task.cern.ch/templates/task-analysis/#user=DavideGerbaudo&refresh=0&table=Mains&p=1&records=200&activemenu=1&pattern=user.gerbaudo.mc12*p1512*n0145a/&task=&from=&till=&timerange=lastWeek). Copied to tier3 (and removed buggy ones).

### n0145 signals

    ./submit.py susy --contTau --nickname gerbaudo --saveTruth --filterOff -f p1328/simplifiedModel_wC_slep.txt
    ./submit.py susy --contTau --nickname gerbaudo --saveTruth --filterOff -f p1328/DirectLightSlepton.txt
    ./submit.py susy --contTau --nickname gerbaudo --saveTruth --filterOff -f p1328/simplifiedModel_wC_noslep.txt
    ./submit.py susy --contTau --nickname gerbaudo --saveTruth --filterOff -f p1328/simplifiedModel_wA_slep.txt
    ./submit.py susy --contTau --nickname gerbaudo --saveTruth --filterOff -f p1328/simplifiedModel_wA_WZ.txt

Jobs done, [monitoring
link](https://dashb-atlas-task.cern.ch/templates/task-analysis/#user=DavideGerbaudo&refresh=0&table=Mains&p=1&records=200&activemenu=1&pattern=user.gerbaudo.mc12*p1512*n0145/&task=&from=&till=&timerange=lastWeek). Copied to tier3.


## n0144


Up-to-date comparisons
[n0142 vs. n0144](https://github.com/davidegerbaudo/susynt-prod-log/compare/n0142...n0144) and
[n0143 vs. n0144](https://github.com/davidegerbaudo/susynt-prod-log/compare/n0143...n0144)
From `workarea/SusyNt/subm_n0144`:

### n0144 data
    ./submit.py data --contTau --filterTrig --nickname gerbaudo -f data12_Egamma.txt data12_Muons.txt
Jobs running, [monitoring
link](https://dashb-atlas-task.cern.ch/templates/task-analysis/#user=DavideGerbaudo&refresh=0&table=Mains&p=1&records=200&activemenu=1&pattern=user.gerbaudo.group*n0144/&task=&from=&till=&timerange=lastWeek)

### n0144 mc
    ./submit.py mc --contTau --nickname gerbaudo -f Sherpa_VV.txt
    ./submit.py mc --contTau --nickname gerbaudo -f PowhegPythia_ttbar.txt
    ./submit.py mc --contTau --nickname gerbaudo -f AlpgenPythia_V.txt
    ./submit.py mc --contTau --nickname gerbaudo --nLepFilter 0 --nLepTauFilter 0 -f Pythia_JJ.txt
Jobs running, [monitoring
link](https://dashb-atlas-task.cern.ch/templates/task-analysis/#user=DavideGerbaudo&refresh=0&table=Mains&p=1&records=200&activemenu=1&pattern=user.gerbaudo.mc*n0144/&task=&from=&till=&timerange=lastWeek)

### n0144 signals
    ./submit.py susy --contTau --nickname gerbaudo --saveTruth --filterOff -f p1512/DirectLightSlepton.txt


## n0143

### n0143 signals

From `workarea/SusyNt/subm_n0143`:

    ./submit.py susy --saveTruth --filterOff --nickname gerbaudo -f p1328/simplifiedModel_wC_slep.txt
    ./submit.py susy --saveTruth --filterOff --nickname gerbaudo -f p1328/DirectLightSlepton.txt
    ./submit.py susy --saveTruth --filterOff --nickname gerbaudo -f p1328/simplifiedModel_wC_noslep.txt
    ./submit.py susy --saveTruth --filterOff --nickname gerbaudo -f p1328/simplifiedModel_wA_slep.txt
    ./submit.py susy --saveTruth --filterOff --nickname gerbaudo -f p1328/simplifiedModel_wA_WZ.txt
Cross section for `wA_WH` updated; see email from Serhan on Jun10
Jobs running, [monitoring
link](https://dashb-atlas-task.cern.ch/templates/task-analysis/#user=DavideGerbaudo&refresh=0&table=Mains&p=1&records=200&activemenu=1&pattern=user.gerbaudo.mc12*n0143/&task=&from=&till=&timerange=lastWeek)

### n0143 mc

The high-priority samples have been submitted by Steve. These are just
a handful of missing samples that Matt needs:

    ./submit.py mc --nickname gerbaudo -f Jimmy_gg2VV.txt
    ./submit.py mc --nickname gerbaudo -f Pythia8B_HFQCD.txt

Jobs done, [monitoring
link](https://dashb-atlas-task.cern.ch/templates/task-analysis/#user=DavideGerbaudo&refresh=0&table=Mains&p=1&records=200&activemenu=1&pattern=user.gerbaudo.mc*n0143/&task=&from=&till=&timerange=lastWeek). Copied
to tier3
[count comparison n0142 vs. n0143](https://github.com/davidegerbaudo/susynt-prod-log/compare/n0142...n0143)

## n0142

### n0142 signals

From `workarea/SusyNt/subm_n0142`:

    ./submit.py susy --saveTruth --filterOff --nickname gerbaudo -f p1328/simplifiedModel_wC_slep.txt
    ./submit.py susy --saveTruth --filterOff --nickname gerbaudo -f p1328/DirectLightSlepton.txt
    ./submit.py susy --saveTruth --filterOff --nickname gerbaudo -f p1328/simplifiedModel_wC_noslep.txt
    ./submit.py susy --saveTruth --filterOff --nickname gerbaudo -f p1328/simplifiedModel_wA_slep.txt
    ./submit.py susy --saveTruth --filterOff --nickname gerbaudo -f p1328/simplifiedModel_wA_WZ.txt

Jobs done, [monitoring
link](https://dashb-atlas-task.cern.ch/templates/task-analysis/#user=DavideGerbaudo&refresh=0&table=Mains&p=1&records=200&activemenu=1&pattern=user.gerbaudo.mc12*n0142/&task=&from=&till=&timerange=lastWeek) and copied to tier3.

## n0140

### n0140 signals

From `workarea/SusyNt/subm_n0140`: add `--saveTruth --filterOff` in `submit.py`

    ./submit.py susy -t n0140 --met Default --nickname gerbaudo -f p1328/simplifiedModel_wC_slep.txt
    ./submit.py susy -t n0140 --met Default --nickname gerbaudo -f p1328/DirectLightSlepton.txt
    ./submit.py susy -t n0140 --met Default --nickname gerbaudo -f p1328/simplifiedModel_wC_noslep.txt
    ./submit.py susy -t n0140 --met Default --nickname gerbaudo -f p1328/simplifiedModel_wA_slep.txt
    ./submit.py susy -t n0140 --met Default --nickname gerbaudo -f p1328/simplifiedModel_wA_WZ.txt

Jobs done, [monitoring
link](https://dashb-atlas-task.cern.ch/templates/task-analysis/#user=DavideGerbaudo&refresh=0&table=Mains&p=1&records=200&activemenu=1&pattern=user.gerbaudo.mc12*n0140/&task=&from=&till=&timerange=lastWeek)
and copied to the tier3 [diff
counts](https://github.com/davidegerbaudo/susynt-prod-log/commit/2ade866de52545d71fc810efcad3b0cdd92eff0e)

## n0139

### n0139a

Fix a bunch of signals `176565,144922,175432,177438,166617` that are
broken (beside the ones that were processed manually since they are
unavailable). Jobs done [monitoring
link](https://dashb-atlas-task.cern.ch/templates/task-analysis/#user=DavideGerbaudo&refresh=0&table=Mains&p=1&records=200&activemenu=1&pattern=user.gerbaudo.mc12*n0139a/&task=&from=&till=&timerange=lastWeek)
and copied [diff
counts](https://github.com/davidegerbaudo/susynt-prod-log/commit/4e776366934c82223b7aa98a15ee2db40a2871f3)
and [diff counts
fixes](https://github.com/davidegerbaudo/susynt-prod-log/commit/546c095498646fb26b9f8f6ef168fb68983b7605)

### n0139 signals

From `workarea/SusyNt/subm_n0138`: add `--saveTruth --filterOff` in `submit.py`

    ./submit.py susy -t n0139 --met Default --nickname gerbaudo -f p1328/simplifiedModel_wC_slep.txt
    ./submit.py susy -t n0139 --met Default --nickname gerbaudo -f p1328/DirectLightSlepton.txt
    ./submit.py susy -t n0139 --met Default --nickname gerbaudo -f p1328/simplifiedModel_wC_noslep.txt
    ./submit.py susy -t n0139 --met Default --nickname gerbaudo -f p1328/simplifiedModel_wA_slep.txt
    ./submit.py susy -t n0139 --met Default --nickname gerbaudo -f p1328/simplifiedModel_wA_WZ.txt
Jobs running, [monitoring
link](https://dashb-atlas-task.cern.ch/templates/task-analysis/#user=DavideGerbaudo&refresh=0&table=Mains&p=1&records=25&activemenu=1&pattern=user.gerbaudo.mc12*n0139/&task=&from=&till=&timerange=lastWeek)

## n0138

### n0138a

From `workarea/SusyNt/subm_n0138`: update `LeptonTruthTools-00-01-04`
(was `01-03`). Change `HforToolD3PD::ALL); // DEFAULT);` (should we
make a tag?)

    ./submit.py mc -t n0138a --met Default -f Jimmy_gg2VV.txt  -p gg2ww --nickname gerbaudo

Jobs running, [monitoring
link](https://dashb-atlas-task.cern.ch/templates/task-analysis/#user=DavideGerbaudo&refresh=0&table=Mains&p=1&records=25&activemenu=1&pattern=user.gerbaudo.mc12*n0138a/&task=&from=&till=&timerange=lastWeek)

Then, from the same area, switch to `SusyCommon-00-00-67-01` [diff
link](https://svnweb.cern.ch/trac/atlasinst/changeset?new=%40Institutes%2FUCIrvine%2FSUSYAnalysis%2FSusyCommon%2Ftags%2FSusyCommon-00-00-67-01&old=%40Institutes%2FUCIrvine%2FSUSYAnalysis%2FSusyCommon%2Ftags%2FSusyCommon-00-00-67),
add `--saveTruth --filterOff` in `submit.py` (not sure we want to have
these by default, ask Steve) and submit (most of) the signal samples

    ./submit.py susy -t n0138a --met Default --nickname gerbaudo -f p1328/simplifiedModel_wC_slep.txt p1328/DirectLightSlepton.txt p1328/simplifiedModel_wC_noslep.txt
    ./submit.py susy -t n0138a --met Default --nickname gerbaudo -f p1328/DirectLightSlepton.txt.ext


Jobs running, [monitoring
link](https://dashb-atlas-task.cern.ch/templates/task-analysis/#user=DavideGerbaudo&refresh=0&table=Mains&p=1&records=25&activemenu=1&pattern=user.gerbaudo.mc12*n0138a/&task=&from=&till=&timerange=lastWeek)
Slepton grid extension without xsec values.

Most of `n0138a` available at the tier3, will not bother fixing
everything since we will move on to `n0139`. Link to [counts commit
for
signal](https://github.com/davidegerbaudo/susynt-prod-log/commit/542fad494a2f7dd40e68c31da94b37dc76f96e51)

## n0135

### n0135 gg2WW
From `workarea/SusyNt/prod_n0135c`
- update `susy_crosssections_8TeV.txt` picking up [this changeset](https://svnweb.cern.ch/trac/atlasoff/changeset/542955/PhysicsAnalysis/SUSYPhys/SUSYTools/trunk/data/susy_crosssections_8TeV.txt)

From `workarea/SusyNt/subm_n0135c`
- update and commit Jimmy_gg2VV.txt [changeset](https://svnweb.cern.ch/trac/atlasinst/changeset/321153/Institutes/UCIrvine/SUSYAnalysis/SusyCommon/trunk/grid/Jimmy_gg2VV.txt)
- `./create_tarball.sh`
- `./submit.py mc -t n0135 --met Default -f Jimmy_gg2VV.txt -p gg2wwJimmy  --nickname gerbaudo`

Jobs done, [monitoring
link](https://dashb-atlas-task.cern.ch/templates/task-analysis/#user=DavideGerbaudo&refresh=0&table=Mains&p=1&records=25&activemenu=1&pattern=user.gerbaudo.mc12*gg2wwJimmy*n0135/&task=&from=&till=&timerange=lastWeek)
Copied to tier3, archived old files `mv \`ls | grep 10601\`
../mc12_n0135_tmp/`, updated counts
[commit](https://github.com/davidegerbaudo/susynt-prod-log/commit/d3cf0fec18285107291f45bb05a7508517f2ebe9)

### n0135e
Re-run Alpgen Z samples with the patch below (on top of n0135d):

    HforToolD3PD::ALL); // DEFAULT);
From ~/workarea/SusyNt/subm_n0135c; [monitoring link](https://dashb-atlas-task.cern.ch/templates/task-analysis/#user=DavideGerbaudo&refresh=0&table=Mains&p=1&records=25&activemenu=1&pattern=user.gerbaudo.mc12*n0135e/&task=&from=&till=&timerange=lastDay) Done, and copied to tier3 (archived obsolete `mv $(ls | grep n0135d| grep Alp) ../mc12_n0135_tmp/`)

    ./submit.py mc  -t n0135e --met Default -f AlpgenPythia_V.txt -p P2011C_Z --nickname gerbaud

### n0135d
The m_{ll} value was only computed for the low mass samples `IsAlpgenLowMass`.
Now fill this leaf for all `IsAlpgenPythiaZll` [changeset](https://svnweb.cern.ch/trac/atlasphys/changeset/76302/Physics/SUSY/Analyses/WeakProduction/MultiLep/trunk/MultiLep/TruthTools.h)

    ./submit.py susy  -t n0135d --met Default -f AlpgenPythia_V.txt -p P2011C_Z --nickname gerbaudo

### n0135c
Implement `IsSherpaZll`, `MllForSherpa` within [MultiLep/TruthTools](https://svnweb.cern.ch/trac/atlasphys/changeset/76055/Physics/SUSY/Analyses/WeakProduction/MultiLep/trunk/MultiLep/TruthTools.h)

    ./submit.py susy -t n0135c --met Default -f AlpgenPythia_V.txt -p P2011C_Z --nickname gerbaudo
    ./submit.py susy -t n0135c --met Default -f Sherpa_V.txt -p Sherpa_CT10_Z --nickname gerbaudo
    ./submit.py mc  -t n0135c --met Default -f Sherpa_VV_buggy_126892.txt --nickname gerbaudo

### n0135b
Add on top of the current tags the patch filtering the buggy Sherpa VV events (radiative b)

    ./submit.py mc  -t n0135b --met Default -f Sherpa_VV_buggy.txt --nickname gerbaudo

### Take 1
Submit the following jobs. The others were submitted by Steve, IIRC
    ./submit.py susy  -t n0135 --met Default -f p1328/simplifiedModel_wC_slep.txt --nickname gerbaudo
    ./submit.py susy  -t n0135 --met Default -f p1328/simplifiedModel_wC_slep.txt --nickname gerbaudo
    ./submit.py susy  -t n0135 --met Default -f p1328/DirectLightSlepton.txt --nickname gerbaudo
    ./submit.py mc  -t n0135 --met Default  --nickname gerbaudo -f p1328/Pythia8_H125.txt p1328/PowhegPythia8_VV.txt 
    ./submit.py mc  -t n0135 --met Default -f p1328/ttbar_syst.txt --nickname gerbaudo

## n0127