-------------
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'theres_no_e_in_whisky'
        email: 'scotsman123@gmail.co.uk'
      }
    }

    distilleries: {
      8: {
        id: 8,
        name: 'Lagavulin',
        region: 'Islay',
        description: 'Founded in 1816, Lagavulin is known for it\'s remarkably smooth Islay malts, thanks to slow distillation speeds and long bareel agings. Good things are worth the wait.'
      }
    }

    bottles: {
      4: {
        id: 4,
        name: 'Lagavulin 16',
        description: 'Smokey, rich, and slightly oily texture, the 16yr is the celebrated signature expression from Lagavulin Distillery.'
        distillery_id: 8,
        age: 16,
        release_year: null,
          photo: "https://img.thewhiskyexchange.com/900/lgvob.16yo.jpg"
      }
    }

    ratings: {
      1: {
        user_id: 1,
        bottle_id: 4,
        rating: 5,
        review: 'My favorite whiskey! Bold and smokey but minimal sharpness.'
      }
    }
  }

  ui: {
    loading: true/false
  }

  errors: {
    login: ['Invalid username or password']

  }

  session: {
    currentUserId: 17
  }
}