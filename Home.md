# xAOD productions

| Production  | Release | SUSYTools | SusyCommon | SusyNtuple | Status | Description |
| ----------- | ------  |------    | ------     | ------     | ------ | ----------- |
| [n0218](n0218) | AnalysisSUSY,2.3.38b | [00-07-17][st10] | [00-02-13][sc13] | [00-04-01][sn14] | running | EOYE recomm. |
| [n0209](n0209) | AnalysisBase,2.3.19 | [00-06-16][st09] | [00-02-07][sc12] | [00-02-07][sn13] | Zee running | First prod. for SUSY2 |
| [n0208](n0208) | AnalysisBase,2.3.18 | [00-06-15][st08] | [00-02-06][sc11] | [00-02-06][sn12] | done | update SUSYTools, Release
| [n0206pup](n0206pup) | AnalysisBase,2.3.14 |[00-06-10][st07] | [00-02-05][sc10] | [00-02-05][sn11] | done | implement pileup reweighting
| [n0206](n0206) | AnalysisBase,2.3.14 | [00-06-10][st07] | [00-02-04][sc09] | [00-02-04][sn10] | done | first move to mc15/rel20 (no pileup reweight)
| [n0205](n0205) | obs. | [05-00-29][st06] | [00-02-03][sc08] | [00-02-03][sn09] | running  | additions and fixes in both [Common][2] and [Ntuple][3] |
| [n0204](n0204) | obs. |[05-00-25][st05] | [00-02-02][sc07] | [00-02-02][sn08] | done  | fix norm |
| [n0203](n0203) | obs. |[05-00-23][st04] | [00-02-01][sc06] | [00-02-01][sn07] | done  | Danny |
| [n0200](n0200) | obs. |[r633624][st03] | [00-02-00][sc05] | [00-02-00][sn06] | part done  | first xaod try |

# NTUP_SUSY productions
| Production  | SUSYTools | SusyCommon | SusyNtuple | Status | Description |
| ----------- | ------    | ------     | ------     | ------ | ----------- |
| [n0159](n0159) | [00-03-23][st02] | [00-01-10][sc04] | [00-01-15][sn05] | running  | same as n0158, store to susydisk |
| [n0158](n0158) | [00-03-23][st02] | [00-01-10][sc04] | [00-01-15][sn05] | done  | off. H truth HLFV |
| [n0157](n0157) | [00-03-23][st02] | [00-01-09][sc03] | [00-01-14][sn04] | done  | H truth HLFV |
| [n0156](n0156) | [00-03-21][st01] | [00-01-06][sc02] | [00-01-11-01][sn03] | done  | low-pt for 3L |
| [n0155](n0155) | [00-03-23][st02] | [00-01-08][sc02] | [00-01-13][sn02] | done  | single lep trig for HLFV |
| [n0154](n0154) | [00-03-21][st01] | [00-01-06][sc01] | [00-01-11][sn01] | mostly done  | [several changes][1], incl. fixes muon, JES,  |
| [n0153](n0153) | | | | done | Fix sherpa WW b-veto |
| [n0152](n0152) | | | | done | HFOR fix Alpgen DY |
| [n0150](n0150) | | | | done | Several changes |
| [n0149](n0149) | | | | aborted||
| [n0145](n0145) | | | | done |compressed samples, WZ truth, ttbar truth, etcone20, new WH signals|
| [n0144](n0144) | | | | | |
| [n0143](n0143) | | | | | |
| [n0142](n0142) | | | | | |
| [n0140](n0140) | | | | | |
| [n0139](n0139) | | | | | |
| [n0135](n0135) | | | | | |

# Todo:
- [done] split intro page into one page per production
- [done] add links to table
- [done] in the per-production page, add link to dash-db monitoring
- [done] commit to repo file with counts, so that we get diffs for free

[1]: https://github.com/gerbaudo/SusyCommon/compare/SusyCommon-00-01-04-01...SusyCommon-00-01-06 "full list"
[2]: https://github.com/gerbaudo/SusyCommon/compare/SusyCommon-00-02-02...SusyCommon-00-02-03 "full diff"
[3]: https://github.com/gerbaudo/SusyNtuple/compare/SusyNtuple-00-02-02...SusyNtuple-00-02-03 "full diff"

[n0218]: https://github.com/susynt/susynt-write/releases/tag/n0218
[n0209]: https://github.com/susynt/susynt-write/releases/tag/n0209

[st10]: https://svnweb.cern.ch/trac/atlasoff/browser/PhysicsAnalysis/SUSYPhys/SUSYTools/tags/SUSYTools-00-07-17
[st09]: https://svnweb.cern.ch/trac/atlasoff/browser/PhysicsAnalysis/SUSYPhys/SUSYTools/tags/SUSYTools-00-06-16
[st08]: https://svnweb.cern.ch/trac/atlasoff/browser/PhysicsAnalysis/SUSYPhys/SUSYTools/tags/SUSYTools-00-06-15
[st07]: https://svnweb.cern.ch/trac/atlasoff/browser/PhysicsAnalysis/SUSYPhys/SUSYTools/tags/SUSYTools-00-06-10
[st06]: https://svnweb.cern.ch/trac/atlasoff/browser/PhysicsAnalysis/SUSYPhys/SUSYTools/tags/SUSYTools-00-05-00-29
[st05]: https://svnweb.cern.ch/trac/atlasoff/browser/PhysicsAnalysis/SUSYPhys/SUSYTools/tags/SUSYTools-00-05-00-25
[st04]: https://svnweb.cern.ch/trac/atlasoff/browser/PhysicsAnalysis/SUSYPhys/SUSYTools/tags/SUSYTools-00-05-00-23
[st03]: https://svnweb.cern.ch/trac/atlasoff/browser/PhysicsAnalysis/SUSYPhys/SUSYTools/branches/SUSYTools-00-05-00-branch?rev=633624
[st02]: https://svnweb.cern.ch/trac/atlasoff/browser/PhysicsAnalysis/SUSYPhys/SUSYTools/tags/SUSYTools-00-03-23
[st01]: https://svnweb.cern.ch/trac/atlasoff/browser/PhysicsAnalysis/SUSYPhys/SUSYTools/tags/SUSYTools-00-03-21

[sn14]: https://github.com/susynt/SusyNtuple/releases/tag/SusyNtuple-00-04-01
[sn13]: https://github.com/susynt/SusyNtuple/releases/tag/SusyNtuple-00-02-07
[sn12]: https://github.com/susynt/SusyNtuple/releases/tag/SusyNtuple-00-02-06
[sn11]: https://github.com/susynt/SusyNtuple/releases/tag/SusyNtuple-00-02-05
[sn10]: https://github.com/gerbaudo/SusyNtuple/releases/tag/SusyNtuple-00-02-04
[sn09]: https://github.com/gerbaudo/SusyNtuple/releases/tag/SusyNtuple-00-02-03
[sn08]: https://github.com/gerbaudo/SusyNtuple/releases/tag/SusyNtuple-00-02-02
[sn07]: https://github.com/gerbaudo/SusyNtuple/releases/tag/SusyNtuple-00-02-01
[sn06]: https://github.com/gerbaudo/SusyNtuple/releases/tag/SusyNtuple-00-02-00
[sn05]: https://github.com/gerbaudo/SusyNtuple/releases/tag/SusyNtuple-00-01-15
[sn04]: https://github.com/gerbaudo/SusyNtuple/releases/tag/SusyNtuple-00-01-14
[sn03]: https://github.com/gerbaudo/SusyNtuple/releases/tag/SusyNtuple-00-01-11-01
[sn02]: https://github.com/gerbaudo/SusyNtuple/releases/tag/SusyNtuple-00-01-13
[sn01]: https://github.com/gerbaudo/SusyNtuple/releases/tag/SusyNtuple-00-01-11

[sc13]: https://github.com/susynt/SusyCommon/releases/tag/SusyCommon-00-02-13
[sc12]: https://github.com/susynt/SusyCommon/releases/tag/SusyCommon-00-02-07
[sc11]: https://github.com/susynt/SusyCommon/releases/tag/SusyCommon-00-02-06
[sc10]: https://github.com/susynt/SusyCommon/releases/tag/SusyCommon-00-02-05
[sc09]: https://github.com/susynt/SusyCommon/releases/tag/SusyCommon-00-02-04
[sc08]: https://github.com/gerbaudo/SusyCommon/releases/tag/SusyCommon-00-02-03
[sc07]: https://github.com/gerbaudo/SusyCommon/releases/tag/SusyCommon-00-02-02
[sc06]: https://github.com/gerbaudo/SusyCommon/releases/tag/SusyCommon-00-02-01
[sc05]: https://github.com/gerbaudo/SusyCommon/releases/tag/SusyCommon-00-02-00
[sc04]: https://github.com/gerbaudo/SusyCommon/releases/tag/SusyCommon-00-01-10
[sc03]: https://github.com/gerbaudo/SusyCommon/releases/tag/SusyCommon-00-01-09
[sc02]: https://github.com/gerbaudo/SusyCommon/releases/tag/SusyCommon-00-01-08
[sc01]: https://github.com/gerbaudo/SusyCommon/releases/tag/SusyCommon-00-01-06
