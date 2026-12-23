# Antoine Savelli

I'm a data operations analyst in Arlington, VA, open to remote. I started with survey and research data at Oregon Tech, Stanford, HarrisX and SimpsonScarborough, and now work with market data in Paramo, my own research system. I'm hands-on with SQL and R, and I'm looking for data operations roles in AI evaluation and data quality, and in financial and market data.

**Making slow data work faster without losing the checks:**

- **HarrisX:** I reworked the SPSS code behind a major monthly client deliverable and added a sheet that catches errors.
- **[SimpsonScarborough](https://antoine-savelli.com/ai-implementation):** I tested an LLM against the vendor that coded our survey answers. The two matched 90 to 95% of the time, and the firm ended a $50k annual contract. I also built a SQL pipeline, with AI assistance, that replaced daily manual data pulls.
- **[Paramo](https://antoine-savelli.com/work#paramo):** a scan of the full price history found severe split errors in 1,182 of 16,163 stock symbols. Checking against SEC Form 4 trade prices caught dividend-adjusted prices mixed in with unadjusted ones.

**Working with AI agents:** in the projects here, AI coding agents write the code under rules and tests I set. I then test their output. I plant errors with known answers to see whether an agent finds them, check results against an independent source, and decide what gets accepted. If a fixed rule can do the job, I use the rule instead of AI. There's more on [how I use AI](https://antoine-savelli.com/approach).

**Start with the one closest to your work:**

- **Data quality: [market-data-checks](https://github.com/antoinesavelli/market-data-checks).** SQL checks for three errors I first found in my own market data: bad stock splits, dividend-adjusted prices mixed in with unadjusted ones, and data used before it was public. It runs on made-up data in a few seconds with nothing to install, and shows what the checks catch, miss and flag by mistake.
- **AI evaluation: [pruvera](https://github.com/antoinesavelli/pruvera).** It tests local AI coding agents on planted defects with known answers. You can read the harness, its tests and the method. The test data is private, so you cannot rerun the numbers.

**Tools I use with local AI models:**

- [torra](https://github.com/antoinesavelli/torra): a local model proposes system commands, and code decides which wait for my approval. Unfinished.
- [pastore](https://github.com/antoinesavelli/pastore): queues requests to my local models and runs only background jobs I have listed and tested.
- [ascolta](https://github.com/antoinesavelli/ascolta): records and summarizes calls with local models, and checks each cited quote against the transcript. It won't start a recording until I confirm everyone agreed.

More at [antoine-savelli.com](https://antoine-savelli.com).
