#!/bin/bash

for i in {1..50}
do
    echo $i
done
nano count1to50.sh
chmod +x count1to50.sh
./count1to50.sh
git clone <your-repo-url>
mkdir linux-final-project
cd linux-final-project
git init
nano count1to50.sh
chmod +x count1to50.sh
git add count1to50.sh
git commit -m "Add script that prints 1 to 50"
git push
# final-project
