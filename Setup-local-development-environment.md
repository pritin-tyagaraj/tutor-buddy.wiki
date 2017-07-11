# Setup
## Install Tools
1. npm - https://www.npmjs.com/
2. Homebrew - https://brew.sh/
3. Github for Desktop - https://desktop.github.com/
4. MySQL Workbench - https://www.mysql.com/products/workbench/

## Install Editor
1. Atom Editor - https://atom.io/

## MySQL
1. `brew install mysql`
2. Start the server `mysql.server start`
3. One-time installation `mysql_secure_installation`
4. Connect with username `root`
5. Create a new schema `tutor-buddy`
6. Copy schema from productive DB to local test DB if desired

# Command Line Actions
## AWS EBS
### Install CLI
`pip install --upgrade --user awsebcli`

### Init
`eb init`

### Deploy
`eb deploy`

### See logs
`eb logs`

## NPM
### Clear proxy settings
`npm config delete proxy`
`npm config delete https-proxy`