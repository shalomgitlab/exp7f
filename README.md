
mkdir StudentManagement
cd StudentManagement

git init

vi student.txt

# Press i and enter:
# Student Management System
# Student Name: Preci
# Roll Number: 10

# Press Esc and type :wq

git add student.txt
git commit -m "Initial commit"

vi student.txt

# Press i and add:
# Grade: A
# Result: Pass

# Press Esc and type :wq

git add student.txt
git commit -m "Added grade feature"

git log --oneline

git tag -a v1.0 HEAD -m "Student Management Version 1.0"

git show v1.0

git remote add origin https://github.com/USERNAME/StudentManagement.git

git push -u origin master
git push origin --tags
