{
    entities: {
        users: {
             1: {
                id: 1,
                username: 'digi',
                email: digi@mail.com
                wallet: 2349,       
          }
        },
        games: {
             1: {
                id: 1,
                title: 'Half-Life 2',
                price: 1999,
                developer: 'Valve',
                requirements: (text),
                platform: 'Steam',
                operating system: 'Windows',
                publisher: 'Valve',
                link: 'valve.com',
                ratings: 'M',
                ratings list: ['blood & gore', 'gun violence' ]
                desc: (text),
                genreIds: [4, 14, 23]
             }
        },
        genre: {
            3: {
               id: 3,
               gameIds: [6, 8, 19, 26]
            }
        }
        charity: {
              1: {
                id: 1
                name: Children's Hospital,
                link: 'childrenshospital.com'
             }
        },   
        userLibraries: {
               1: {
                ownerId: 1,
                gameId: 1,
                purchaseDate: '12/1/07 12:13pm',
               }
        },
        shoppingCart: {
               1: {
                gameIdsInCart: [3, 5, 9]
               }
        },
    },

    ui: {
         loading: true/false
    },

    session: {
               currentUserId: 1,
    },

    errors: {
              {
               sessionErrors: ['invalid password'],
               shoppingErrors: ['insufficient funds'],
              }
    }
  
}