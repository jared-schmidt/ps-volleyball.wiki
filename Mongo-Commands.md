`qz2wQEp4QzWvutbc6 - jared - db.users.update({'_id':'qz2wQEp4QzWvutbc6' },{$set: {'profile.title': 'Statistician'}})`
`SmDTr7DRSsreoCqky - pete - db.users.update({'_id':'SmDTr7DRSsreoCqky' },{$set: {'profile.title': '#1 Ball Handler'}})`
`vtxXCErqXNRHk7D66 - jon - db.users.update({'_id':'vtxXCErqXNRHk7D66' },{$set: {'profile.title': 'Commissioner/ Acting Pole Handler'}})`
`yx4zYR3AYifLi2tqt - randy - db.users.update({'_id':'yx4zYR3AYifLi2tqt' },{$set: {'profile.title': 'Elder / God of Volleyball'}})`
`zsM4b6eMvcAJ5e4ct - dave - db.users.update({'_id':'zsM4b6eMvcAJ5e4ct' },{$set: {'profile.title': 'Elder'}})`
`d5WAYwEX9FunGH7Fe - chris - db.users.update({'_id':'d5WAYwEX9FunGH7Fe' },{$set: {'profile.title': 'Elder'}})`
`BX6xLEanRoRGKRvpm - lou - db.users.update({'_id':'BX6xLEanRoRGKRvpm' },{$set: {'profile.title': 'Founder'}})`


Change Active
`db.users.update({'_id':''}, {$set: {'profile.active': false}})`

Pull From Team
`db.team{1/2}.update({'_id':'id in collection'}, {$pull: {'team': {'_id': 'ID OF PLAYER'}}} );`