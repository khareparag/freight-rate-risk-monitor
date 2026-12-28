# Contributing

Data corrections, new quarters and method questions are all welcome. Open an issue first for
anything larger than a small fix.

## Report a data issue
Use the data issue template. Name the market, mode and quarter, the value you see here, the value
at the source and a link to it.

## Change code or data
1. `pip install -r requirements.txt`
2. For new quarters, run `python code/fetch_data.py`.
3. Run `python code/analysis_fr.py` and `python code/analysis_upgrades.py`.
4. Commit the regenerated files, then run `python code/check_results.py`. It compares the results
   with the last commit and checks the main README figures.
5. Open a pull request that says what changed and why.

If a published figure changes, update the README and the matching line in `code/check_results.py`
in the same pull request.

## Ground rules
- Public, reusable data only. No client rates and no licensed benchmark data.
- Keep the stated limits: H51 includes passenger air, and the results are index tendencies, not
  realised savings.
- Contributions are released under the MIT licence.
