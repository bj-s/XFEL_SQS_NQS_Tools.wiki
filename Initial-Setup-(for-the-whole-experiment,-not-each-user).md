Here you find how to get a local git repository on XFEL infrastructure. 
_This is probably no new information for experienced git users_

# Local Git Repository 
 
## Structure

GitHub >> Local Git @ XFEL >> Working Copy for each user

## How to
```
cd [experiment directory]/usr/Software/ 
git clone --bare [URL to repo]
```

eg.

```
cd /gpfs/exfel/exp/SQS/201802/p002195/usr/Software/ 
git clone --bare https://github.com/bj-s/XFEL2019_OnlineAnalysis.git
```