## October 5, 2026
1. Asked to sort a shared file and label data points.
2. Worked with the Claude agent to sort through jsonl file and create a script that would accomplish these things. I have minimal experience (2 years ago!) with Python, so the agent aided me in this. I tested it multiple times to make sure it worked correctly. I also viewed the results and tweaked the script to adjust the output. There were duplicates of data points, and I was able to remove most of these without deleting any files or creating major labeling issues (so far as I know!)
3. Sent output to Mrinaal, and he requested both script and output file in a pull request on CaseNoesis git. 
4. Created a fork, uploaded files, then created a pull request so he can review the output.

## October 7, 2026
1. Began working on the next assignment. This required sorting through pdfs and creating a csv file. 
2. Some specifications were sent ahead of time and I worked with Claude agent to tackle them. 
3. We made quite a lot of headway. We managed to create a couple of scripts to sort and label pdfs, created a csv, found and identified duplicates, and put together a file with all the information. 
4. I ran out of time, but I need to review the information before officially doing a pull request.

## October 9, 2026
1. I received an email from Mrinaal laying out some information about
* What was built
* What was collected
* Deliverables
2. The deliverables are as follows:
* Red-team and quality assure the collector. Try to break it. Check that a saved record matches the source it claims, that provenance is present where the docs say it is, and that PACER is not purchased unless --charge-pacer and --max-spend are set.
* Reproduce the corpus locally from the public JSONL files in data/collected/public/. Document what worked, what blocked you, and any gap between those files and a rerun.
* Write the findings on this issue.

* I have worked with Claude on this topic and received some feedback, but I am uncertain about submitting it. I want to run my own tests first.

## October 14, 2026
* I went through and reproduced everything that Claude caught using Python. I am not well-versed in Python, but I was able to reproduce each test with some internet help. I posted my findings to Mrinaal. 
* I decided to see if anything else could be an issue and found two interesting issues:
1. ECF was not blocked, but Pacer was ('Electronic Case Files' is similar to Pacer, but is the court's system behind Pacer).
2. Windows path escape (I think Mrinaal uses a Mac, so this wouldn't necessarily be an issue he would come across-we'll see!)

## October 16, 2026
* On my branch of casenoesis, I worked on the labeling-rule fix and its test. I also fixed and tested the rename-script safety.
* Reran the labeller, and tracked down the missing cyber manifest.
* Added Addendum 3 to issue: M9, the SSRF finding which Claude helped me confirm on Windows.
* Added Addendum 4 to issue: M10, the trial-rule bypass. Also ran safety tests on PACER rules.
* Created a clean branch with labeling if Mrinaal wants it. (going to email him now).