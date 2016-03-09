# Approach

This approach is very simple:

1. Create a 'Lang' class
2. Add languages string  based on a 'yaml/json' tree approach
3. Create some shortcuts
4. Add you 'Lang' class in ExtJS's Application requires section
5. Use it

## The 'Lang' class template
    Ext.define('Lang',{
        singleton : true

        ,config : {
            currentLang : null,
            defaultLang : 'us'
        }
        
        ,getStrings: function(lang) {
            if (!lang || !Ext.isDefined(this.strings[lang]))
                lang=this.getDefaultLang();
            if (Ext.isString(this.strings[lang])) // got an aliase
                lang = this.strings[lang];
            return Ext.isDefined(this.strings[lang])
                    ? this.strings[lang]
                    : { };
        }
    
        ,t : function(label, lang) {
            var path = label.toLowerCase().split('.'),
                p = this.getStrings(lang); // strings
            for (var i = 0; i<path.length; i++) {
                if (Ext.isDefined( p[ path[i] ]))
                    p = p[ path[i] ];
                else return '<<' + label + '>>';
            }
            return p;
        }
    
        ,constructor : function(config) {
            this.initConfig(config);
            if (!this.getCurrentLang())
                this.setCurrentLang( this.getDefaultLang());
        }

        strings: {
            'us_US': {
                'hello_world': 'Hello World!',
                'map' : 'Map'
            },
            'fr_FR': {
                'hello_world': 'Bonjour Le Monde!',
                'map' : 'Carte'
            },
            'es_ES': {
                'hello_world': 'Ola el Mundo!',
                'map' : 'Carto.'
            }
        }
    });
    var i8n = function(label, lang) { return Lang.t(label, lang); };

## Usage
    i8n('hello_world')
    i8n('map')
