
git config --global user.name Gauswami2504
git config --global user.name riyagauswami610@gmail.com

gh repo create Gauswami2504/extrenal_exam_052 --public
gh auth login
git init 
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/Gauswami2504/extrenal_exam_052.git
git push origin main 

