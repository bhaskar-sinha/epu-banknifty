Inputs for vix_extension.py. Run "python vix_extension.py" from the folder that
holds main.tex. It rewrites tables/vix_har.tex and tables/vix_oos.tex.

rv.csv          Daily realised variance of Bank Nifty from June 2021, computed from
                one-minute bars. Delete it and add banknifty_1min.csv (datetime, open,
                close) to rebuild it from the bars.
                  before 2022  github.com/sandeepkapri/BankNifty-Data
                  from 2022    github.com/technovusin/banknifty-historical-data
india_vix.csv   Daily India VIX close.
                  to 23 Nov 2026    github.com/rahilkhan-acadmic/wasla, pull request 57 (NSE files)
                  after that date   github.com/prathmeshgupta/nse-iv-surface-and-pcr
                  checked against   github.com/nathamlan2020-create/nsedata (Yahoo Finance)
epu.csv         Monthly India EPU, github.com/datasets/economic-policy-uncertainty
events.csv      The 58 events in the appendix, dated by session.

Downloaded 26 December 2026. The script prints its estimates beside Table 9, column 3.
