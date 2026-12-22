pipeline{
agent any

parameters{
string(name: 'FILENAME' , default: 'test.txt')
string(name: 'CONTENT' , default: 'Hi Terraform')

stages
stage ('Terraform') {
steps{
sh 'terraform init'
sh 'terraform apply -auto-approve -var="filename=$(FILENAME)" -var="content=$(CONTENT)"'
}
}
}
}

