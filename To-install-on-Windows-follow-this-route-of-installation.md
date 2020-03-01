# Sort log for installing on windows   
install git (url [https://git-scm.com/download/win](https://git-scm.com/download/win))    
install npm and nodes (url  [https://www.npmjs.com/get-npm](https://www.npmjs.com/get-npm))    
     
install postgresql (dont need to instal its management tool, but you can if you want).   
for easier creation of a user and right assignment find on the www and instal pgAdmin v4   
create a dbuser and password

go to your desired green gekoo folder and type   
git clone https://github.com/mark-sch/GreenGekko.git   
   
To make use of the postgresql database adjust the following files:   
line 1 in gekko\config\adapters\postgresql.toml => set your dbuser and password   
line 20 in gekko\web\vue\public\uiconfig.js => change to=>  adapter: 'postgresql'   
line 60 in gekko\web\routes\baseconfig  => set your dbuser and password   
line 112 in gekko\test\test-config.json => set your dbuser and password   

command line :    
cd gekko    
npm install    
cd exchange    
npm install    
cd ..    
     
update exchanges     
cd exchange/util/genMarketFiles/     
node update-kraken.js     (or another)       


If you launch gekko as in node gekko --ui
And you get an error **TypeError: checkFn is not a function**
Which might happen a few days later after you had it running, delete the okex exchange wrapper
Which you can find under  \GreenGekko\exchange\wrappers
