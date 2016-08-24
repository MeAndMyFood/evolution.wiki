Erster Start nach Installation
- Keine spezielle Reaktion

Erste Erfassung
- Bedienungsanleitung kommt
- Bedienungsanleitung kommt nie mehr, wenn gelesen oder mit `Nein` geantwortet

E-Mail-Adresse
- Wird ab dem 4. Start (?) resp. Erfassung (?) jedes 2. Mal (?) abgefragt

24-Stunden-Erinnerung
- Kommt, wenn 24h lang keine Erfassung abgespeichert wurde

Erinnerung zur festen Uhrzeit
- Kommt immer, auch wenn etwas in der Zwischenzeit erfasst wurde

## Code

Sourcecode controller/Main.js

   `
        //<debug>
        Ext.Logger.info("Application launched");
        //</debug>

        // Destroy the #appLoadingIndicator element
        Ext.fly('appLoadingIndicator').destroy();

        Sett.loadSettings();

        //load news and set language filter
        var newsStore = Ext.getStore('News');

        //filter for the language
        var langFilter = new Ext.util.Filter({
            property: 'sys_language_uid',
            value: Util.getSysLanguageUID()
        });
        newsStore.setFilters(langFilter);
        //only load news if data transmission is allowed
        if (Sync.allowedToSendData()) {
            newsStore.load();
            // add new news to newsRead storage as unread news
            newsStore.each(function(record,idx){
           //  if (!NewsRead.newsExist(record.get('uuid'))){
            //    NewsRead.saveNewsRead(record.get('uuid'));
          //   }
            });
        }

        //get stores
        this.tryLoadingOfflineStores();

        this.newSite;

        //all menu views
        this.viewEnum = {
            HOME: "home",
            ADD_SUB: "addSub",
            INFO_SUB: "infoSub",
            LAST_SUB: "lastSub",
            PAST_SUB: "pastSub",
            STATISTICS: "statistics",
            HELP: "help",
            FEEDBACK: "feedback",
            RECOMMEND: "recommend",
            NEWS: "news",
            SETTINGS: "settings",
            LEGAL: "legal",
            IMPRESSUM: "impressum"
        };

        this.currentView = this.viewEnum.HOME;

        window.callBack = function (msg) {
            //<debug>
            Ext.Logger.info(msg);
            //</debug>
        };

        Ext.Viewport.setMenu(
            Ext.create('MAMF.view.Menu'), {
                side: 'left',
                reveal: true
            }
        );

        // add Badge to menu and news, if new news are available
        /*
        if (NewsRead.hasRecords() && NewsRead.getNumberOfUnreadNews() > 0){
            this.getMenuButton().setBadgeText('1');
            this.getNewsButton().setBadgeText(numberOfNews);
        }
        */

        //create user data if they do not yet exist
        if (!Use.hasRecords()) {
            this.createUserData();
            //user data exist, increase number of startups
        } else {
            Use.increaseNumberOfStartups();
        }


        //Done by Yandy
        var prov = Use.getProvenience();

        //<debug>
        Ext.Logger.info("Provenience: " + prov);
        //</debug>

        var showPopups = false;

        //Check if prov is set(this is actually the first start of the application)
        if (prov === undefined || prov === null) {
            //<debug>
            Ext.Logger.info("Show the ProveniencePanel");
            //</debug>
            //prompts the user for provenience
            if(showPopups){
                this.showProveniencePanel();
            }

        }
        else {
            //<debug>
            Ext.Logger.info("Provenience was already set");
            //</debug>

            //<debug>
            Ext.Logger.info("Number of startups: "+ Use.getNumberOfStartups());
            //</debug>

            if ((Use.getNumberOfStartups() % 5) === 2 && Use.getEmail() === ''){
                if(showPopups){
                    this.getApplication().getController('Settings').showUserEmailInput();
                }

            }
            else {  //When the email box input is not shown, show the notification time if available
                var notificationTime = Use.getNotificationTime();
                //<debug>
                Ext.Logger.info("Notification: "+ notificationTime);
                //</debug>
                //Test if there is a previous notification time or not
                if(notificationTime !== null && notificationTime !== -1){
                    if(showPopups) {
                        Use.configureSchedule(notificationTime);
                    }
                }
            }
        }
        //End
        
        //get the creation date of the latest submission
        var creationDate = Sub.getCreationDateOfLatestSubmission();
        if(creationDate !== null){
            //<debug>
            Ext.Logger.info("Latest submission was created on: " + new Date(creationDate).toLocaleString());
            //</debug>
            
            var msDay = 1000 * 3600 * 24;   //ms in a day
            var currDate = new Date();
            var diff = currDate - creationDate; //diff in ms
            
            //ask user if somethin was discarded if the last report was al least one day ago
            if (diff > msDay) {
                //<debug>
                Ext.Logger.info("Will ask user if there is something to report");
                //</debug>
                this.remindUserToReport();
            } else {
                //<debug>
                Ext.Logger.info("Last created submission less than 1 day ago");
                //</debug>
            }
        }else{
            //<debug>
            Ext.Logger.info("No existing submission, will not remind user to report");
            //</debug>
        }



        //piwik data to be sent only once for the current user
        _paq.push(['setUserId', 1, Use.getUserId(), "visit"]);
        _paq.push(['setCustomVariable', 2, 'version', Util.getVersion(), "visit"]);
        _paq.push(['setCustomVariable', 3, 'lang', Loc.get_lang(), "visit"]);
        _paq.push(['setCustomVariable', 4, 'langsetting', Loc.get_select_mode(), "visit"]);
        _paq.push(['setCustomVariable', 5, 'userkey', Use.getUserId(), "visit"]);`

