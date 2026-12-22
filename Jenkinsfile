pipeline{
agent any

parameters{
string(name: 'FILENAME' , defaultValue: 'test.txt')
string(name: 'CONTENT' , defaultValue: 'Hi Terraform')
}
stages{
stage ('Terraform') {
steps{
sh 'terraform init'
sh 'terraform apply -auto-approve -var="filename=${FILENAME}" -var="content=${CONTENT}"'
}
}
}
}

