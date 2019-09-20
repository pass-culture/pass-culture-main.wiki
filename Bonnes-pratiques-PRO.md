# REACT

Voir l'article https://github.com/betagouv/pass-culture-main/wiki/Principes-d'architecture-Front

## Ajouter les propTypes s'ils sont manquants
- object vs shape

## Container 
connecté au store
Il contient :
le dispatch t via mapDispatchToProps puis appeler ces fonctions via les props
Ex : BETAGOUV/pass-culture-main/pro/src/components/pages/Bookings/FilterByVenue/FilterByVenueContainer.js

```js
export const mapDispatchToProps = dispatch => ({
  loadVenues: () => {
    dispatch(
      requestData({
        apiPath: '/venues',
        stateKey: 'venues',
        method: 'GET',
      })
    )
  },
})
```

```js
<input
  id="isDigital"
  className="pc-checkbox input"
  type="checkbox"
  onClick={() => this.props.selectOnlyDigitalVenues(!isDigital)}
  defaultChecked={isDigital}
/>
```



***

# JAVASCRIPT : Privilégier la syntaxe ES6

## Remplacer les guillements par des simple quotes
## préférer arrow function à la syntaxe avec function

```js
export function configureFetchCurrentUserWithLoginSuccessAndOffers() {
  fetch.mockResponse(JSON.stringify({ email: 'michel.marx@youpi.fr', hasOffers: true, hasPhysicalVenues: true  }), {
    status: 200,
  })
}
```
devient

```js
export const configureFetchCurrentUserWithLoginFail = () => {
  fetch.mockResponse(
    JSON.stringify([{ global: ['Nobody is authenticated here'] }]),
    { status: 400 }
  )
}
```

## Décomposition

```js
const offererId = ownProps.offerer.id
```
Plutôt utiliser la décomposition :

```js
const {offerer: {id: offererId}} = ownProps
```

# Sous répertoires
tu peux créer un sous dossier FilterByVenue et y mettre ces deux fichiers (bonnes pratiques)

## Sortir en fonction privée de la classe

ex
```js
<button
  className="close pl12"
  onClick={() => dispatch(closeNotification())}>
</button>
```


***
 
# TEST

## renommer le répertoire tests en __specs__

## Où mettre le shallow -> when si actions



## Saut de ligne entre les describe et les it quand il y en a plusieurs




```js
describe('should display a notification', () => {
  it("should display a notification when current user has no offers and has digital venues", () => {})})

  it("should display a notification when current user has no offers and has digital venues", () => {})})
})

describe('should display a notification', () => {})
```


## Globalement, déclarez les props avant et affecter les valeurs dans un beforeEach

Exemple:
```

let props
let dispatch

beforeEach(() => {
    dispatch = jest.fn()
    props = {
         dispatch,
         propOne: ...,
         propTwo: ...
    }
})

```

De cette manière, dans chaque test, si on a besoin de modifier une prop spécifique à notre test, on peut procéder comme ça :

```

it( ...., () => {
     // given
     props.propOne = <nouvelle valeur>
     ....
})

```

Cela permet d'avoir un code plus concis et factorisé





