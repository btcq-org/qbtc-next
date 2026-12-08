# Commit map for the Zenith audit (December 2026)

The history of `btcq-org/qbtc` was rewritten to change commit metadata only (author and committer names, and branch names in merge messages). File contents are untouched: every rewritten commit has the same tree hash as the commit it replaces, so the audited code and the fixes are byte-for-byte the same under the new hashes.

To check a row, run `git rev-parse <hash>^{tree}` on the old and the new hash; both print the tree hash in the last column.

## Audited commit and fix pull requests

| Commit | Old hash | New hash | Tree |
|---|---|---|---|
| Audited commit (main) | `2c5593dac3d3ff6c0d76647caff30858a5a7b158` | `c211f961ea660c6958b177682d65a5e2bd9aaf15` | `2a0aed1c559024fa52a8b7ba9eba33ddbc12c211` |
| PR #236 head (`fix/claim-dry-run`) | `35aa291e4dcd67e6cd7da8f9865d935e95382e03` | `3737806402d60bcba34f74e351e4cb32b8318e62` | `ad2ab99b5bc529229b8bb9b0645c5e52f6eea408` |
| PR #237 head (`fix/validate-genesis-at-init`) | `53d4568eca29a3c7cfbd0c9beeaa9bf957d0b973` | `afaa17c7d150e6cae41e6700b73b746f6751575d` | `3e625dfc18c8cdb5b2b54966408caca83991f90b` |
| PR #238 head (`fix/module-accounts-at-genesis`) | `a56a08abe46a56e0f2bc783f483c34eea2bcf0ef` | `a448d0355c5c5c4d883da44c1c0ecddaac9a605d` | `ba82f80e38ff967e85b3fbf5d22ccace9b4a359a` |
| PR #239 head (`fix/free-claim-fee-fields`) | `d29bac079574a2e850862b889f4365da6cdebc08` | `e4658b1ee9703df8e5d610dc26d86ec1532236b2` | `e9fb3a79387f9b9cf7e55b2ebef4729742478467` |
| PR #240 head (`fix/nested-claims`) | `57ecaec131ddc5a01a44c9a9e7a3d6d9d9e4d6ef` | `daa4cfe97bc1151c7052291ac26155eb08298764` | `88e32d44955bf3607afa966a7e13af0f906c1594` |
| PR #241 head (`fix/memo-claim-sighash`) | `b5aca92dd2e4b6de6a897e605ccebccc74c7ba48` | `f9e9be28e887268a3f7ee67404902e0469853a51` | `2e8f558074d5644c992f8cf55c4b60086fbf9cd5` |
| PR #242 head (`fix/canonical-utxo-txids`) | `4b4da36a8efbe8e1d36598847aaa3543e1148daa` | `f2d0da047c179b0353e2ca52ee01ff5038a48cd4` | `86bdf4cedf37afcf991a94abf33de854a2c80287` |
| PR #243 head (`fix/enabled-sign-modes`) | `46d0d25ba154b8a527f65eac78e85485ee772852` | `7cc2c2c4720b115e4ca1e900754f7ebaaa76f123` | `6649dfea2ccde64a145792bb2da6ad5164615c8c` |
| PR #244 head (`fix/claim-event-broadcaster`) | `ef52ec800aabf1f706bb2cb5a911888d3fd0aa8f` | `b63d1db73367d09928f054000ea6a319f9476ff0` | `edce728684f17bb9ba69dc4bb300ede3c48a2261` |
| PR #245 head (`fix/genesis-utxos-or-snapshot`) | `e557a390bd32b745669169e959be82f57aa877ba` | `49e5b588904023f3db80b595567247ea78d9db9b` | `38291611e7e17caa8a8973019553ce9771935de9` |
| PR #246 head (`fix/validator-key-types-guard`) | `7f7bb4436f27683a6497b676ad39cabe731a2ea5` | `3572f277fd5f01ea46c90c98bdb54c3d284f32ed` | `105cc61f1d4d94696abfc42c58bc036827bc5ea7` |
| PR #247 head (`fix/cli-ml-dsa-keys-only`) | `237a3994c5da989beaeea760b773efefbf22b5ea` | `93c0288a984cdd889d33f3567048b53fdb3e9738` | `7bcbaa8e7b69aa04acb9b29ef1779181dd3a825e` |
| PR #248 head (`fix/free-claim-no-timeout`) | `31ac4edbdbb82f04c8e2f6ea7a6ed726494a199f` | `866f667b839462391f45c980b2264ac6d18ed765` | `b3fdb785078051cdb1f498d883ac92db6adad4c5` |

## Release tags

| Tag | Old hash | New hash | Tree |
|---|---|---|---|
| `v1.0.0` | `3be6bf68875143518cb1bc6221030cef12c022de` | `469032aa93af53ecc94f87a4cc02a65b547ddd82` | `c6215b722deb757aefa0b15f9c8102ce286c0d89` |
| `v1.0.1` | `316fb221c766f1c3f6fea5a61260ffdd02f860f1` | `8fbc83b907c184422ccfa5bf4c95ad7356c2481a` | `fd879bdab0d5ae285b1993ac58592cd22cdb37fe` |
| `v1.0.2` | `9adb835d63973dcc2d612817320631502559a939` | `57661be934ec59ad2e5d32eff39d23746a72d7cd` | `cb38e8460d0f295190cd380713183f3e571c441c` |
| `v1.0.3` | `6ff75b8a2396ba530101c35441a5dd2f888e1b8b` | `ecb09afcfb97f3ec8aecb827afdb0fe1534992aa` | `d67d824e3ea8fe68190e5da37d565aa0b03836fc` |
| `v1.0.4` | `76a2c2642af7d3af81fa8389bf780e5fa46cf9f1` | `1661dc9300e44c3a511498390467a7f69f6514a7` | `c4cd57d25a20cf6adbe6b06abf3f09ad74d42273` |
| `v1.0.5` | `b42779cc6984e840ee5e1aa7304f1977103f529d` | `26b5f546f44c2f3e668285e95a06b94094f44f1a` | `5e8436c09772d52c59408c07b2aa7265f8e3d618` |
| `v1.0.6` | `939aebdd939e10042521f42ab98bb35c5d63adb7` | `3204c92077e9d6f74efd43eccb6fe2eea01fa34d` | `727dc27d579a4dad414f909ab542501fd2d64922` |
| `v1.0.7` | `093fcc8210355136150f559f1063b34bbc0e5adb` | `d15a18cb3feb6d5d959ad250f534d37c3a5e8398` | `cebd13b784b3fd446f414e8801521a4f423d1e63` |
| `v1.0.8` | `7c537eb8eb10ad316b97d2376842403440389204` | `82c210b4c08deabe4ee4f98a552ce63bd338f24a` | `26d8ba3027d9ea83d142349267a43c90fe996d3f` |
| `v1.0.9` | `7c537eb8eb10ad316b97d2376842403440389204` | `82c210b4c08deabe4ee4f98a552ce63bd338f24a` | `26d8ba3027d9ea83d142349267a43c90fe996d3f` |
| `v1.0.10` | `5b1807e9a6174c1b23e5d2def2003328baee0ef7` | `97a69a80939a98496c9b67562c5cd2777dc94ad5` | `3a06d0431b630ae4706d21cbb9a23b97d67677a5` |
| `v1.0.11` | `20cd95e04be7bfff151d1515529320764cbf4b80` | `80068ba5d4c85a634feb875d1adc732ff702267d` | `007ce50b98a9e8f5220daed600227ecc7088126c` |
| `v1.0.12` | `8027b2f50862ad3d78927698c14de4205e21a755` | `aa871787ebc3481179f984b2feb03948b1e65d0a` | `b65758812d9bed518054ef6855f71863a5d59c71` |
| `v1.0.13` | `6ccd8bf12cdad721b606791c903d78282cf835e1` | `59361e75137b84d91191b5801a9cf75aa6f4090f` | `14a115dede5453bc589952b4f32743ffbe7dc227` |
| `v1.0.14` | `643a17dfa1f04b445735777e26324e0dacccd347` | `37fc7306429d201866f68891dc436e88777d4e0d` | `5610d0ee0b438b63d2c881589c77a9177b76e5f3` |
| `v1.0.15` | `8ec8658d88389d88e2e12f8f493713be6bf0ceba` | `474bc8bd7b8a47eeafe2b7c92003cdbe87574f75` | `f07687bd129d0d846b90671eebd9826320873ce3` |
| `v1.0.16` | `3a0f975dec24f1e41964e5d43c56023784468c0b` | `e7688267013bf73d5bd56e71f9710a0525d868d9` | `52eec2be2e16c1aa1cb9a0a9874d7b5cd725a21c` |
| `v1.0.17` | `da34dd5f782753a304aa91270e14dda82933d802` | `49077ec88966aaece2ee277ce36d7a01a9fb6217` | `39d5d1c51fec55457a48ddbee04f39ce249f68b8` |
| `v1.0.18` | `9665ebc153d4bfe8f5e5c67a5b2d6081099c0153` | `0c61d0b60c5b069d0cfee7ba3e6386f2506fb3cd` | `26bc22f08849fb613f7bec3f41a3cdf4a52c3560` |
| `v1.0.19` | `06ba519085591fc1f39381c3aa88b3e880e7a285` | `27c961bfd9c782d24a8e62507818fca7ac50af9a` | `c434ebe773c98a8269ae95706abddeda57d92592` |
| `v1.0.20` | `4bc87a2b511d864dece450bc1eddd5093ac29d46` | `e88d5354495fbf1b1d92d4887d7140abf993d6ee` | `019a7ac2d33c734ecbb2cd7297a4b29befc37937` |
| `v1.0.21` | `33a9de675ae94768fb67bb2ae10a93566bef7345` | `025195e0bcdc7322e830f104e185ce54bd4e63a8` | `36c5e57a95b55ccbc189e9afc86286e5854217c8` |
| `v1.0.22` | `aa9afb751366cce40b2bca5485c626137e9ec61b` | `b91f7c3694f43a71344d3482b73199b1f69ce199` | `bdfe495015c97f0be709fe7a349d6153d09fd507` |
| `v1.1.1` | `83c36fdd7bc6cf4fdac08b1dfd7c12f83a41fc95` | `d51e3898e53ad41632e9feee0535f670cbb8d4b1` | `3ed57d86da5d5a3fb51f6fbcee3d468448d74423` |

The full map of all 654 commits is in `commit-map.txt` next to this file (old hash, new hash per line).
