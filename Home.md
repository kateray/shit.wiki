# Git
### Delete all untracked files (only if you *really* want to)
`git clean -f`
### ...and directories
`git clean -f -d`
### Clean up commit history (squash multiple commits) on the same branch
`git rebase -i HEAD~3`

# Docker
### clean it up
`docker volume rm $(docker volume ls -qf dangling=true)`


`docker system prune -a`

# SCSS
### interpolation
`#{$sliderWidth}px`

# Command Line
### View history
`$ history`

### Write to zshrc
`$ echo 'export WORKON_HOME=~/Envs' >> ~/.zshrc`

### Count words in file
```
wc -l : Prints the number of lines in a file.
wc -w : prints the number of words in a file.
wc -c : Displays the count of bytes in a file.
```
### Download & unzip file
```
wget FILE_URL
unzip FILE
```
### Copy all file contents including hidden files
`cp -r ../FOLDER_NAME ./`

### Reload shell
`source ~/.zshrc`

### Look at response headers
`curl -v 'https://www.aclu.org/careers_staging' > /dev/null`

# Vim
### cut current line
`dd`
### paste
`p`
### Insert mode
`i`
# Keyboard shortcuts
### Move full line
`Ctrl+Cmd+up/down`
### Select line (hit multiple times for multiline)
`⌘-L`
### Select text to end of current word
`Shift + Option + Right Arrow`
### Delete current line.
`ctrl + shift + k`
### Duplicate line
`Cmd + Shift + D`
### Select all instances of currently selected word
`Cmd d`
### page down
`Ctrl-F`
### page up
`Ctrl-B`
### paste without formatting
`Shift + Option + Cmd + V`

# Python
### Create new virtualenv
`mkvirtualenv PROJ_NAME`
### Exit current virtualenv
`deactivate`
### Attach to existing virtualenv (using my [alias](http://newcoder.io/begin/setup-your-machine/))
`workon PROJ_NAME`
### Use virtualenv in an IPython notebook
```
workon PROJ_NAME
pip install ipykernel
python -m ipykernel install --user --name=PROJ_NAME
```

# React
### Get react's actual event
`e.nativeEvent`
### Write callback directly in view code
`onClick={() => {this.props.onDelete(this.props.data.uid)}}`

# Redux
### Reducer patterns
[nested objects](https://github.com/kateray/crying/blob/789033945945a4f5c0315cb7665b991b173492bf/src/reducers/pins.js)

# Node
### Install node module for dev env
`npm install babel-loader --save-dev`

# Yarn
### Global install
`yarn global add`

# Sequelize
### Get it started

`npm install sequelize --save`

`npm install -g sequelize-cli`

`sequelize init`
### Create new model
`node_modules/.bin/sequelize model:create --name User --attributes uid:string,facebookId:integer`
### Create migration
`node_modules/.bin/sequelize migration:create --name add-privacy`
### Run migration
`node_modules/.bin/sequelize db:migrate`
### Undo migration
`node_modules/.bin/sequelize db:migrate:undo`
### Generate Seed file
`node_modules/.bin/sequelize seed:generate --name other-users`
### query
`User.findAll().then((users)=>{console.log(users)})`

`Mix.count().then(c=>{console.log("there are " + c + " mixes")})`

`Pin.findAll({where: {userId: 2}, raw: true}).then((pins) => console.log(pins))`

`Pin.findOne({order: [['createdAt', 'DESC']], raw: true}).then((pins) => console.log(pins))`

# Local host forwarding
`~/Downloads/ngrok http 3000`

# Heroku
### Download heroku database 

```
heroku pg:backups:capture
heroku pg:backups:download
pg_restore --verbose --clean --no-acl --no-owner -h localhost -U myuser -d mydb latest.dump
```

### Add heroku remote
`heroku git:remote -a APP-NAME`

### Run sequelize migrations on heroku
`$ heroku run sequelize db:migrate --env production -m --app bookshelfwebsite`

### Run sequelize seed on heroku
`heroku run sequelize db:seed --seed 20170927150515-other-users.js --env production --app cryinginpublic`

### Run a heroku node console
`heroku run node`

# Sidekiq
### Clear sidekiq queue
`Sidekiq.redis {|r| r.flushall}`

# Rails
### Precompile rails assets locally
`rake assets:precompile`

# Postgres
### Create pg db
`$ psql`
`$ CREATE DATABASE mydb;`
`$ \q`

### Create pg table
```
CREATE TABLE tablename (
  property type
)
```