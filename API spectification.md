For now, the API of the Kasa application is very simple, it's only an array of Housing objects representing housing offers for rent. No way to write to the back end.

## Type description

Housing is an object representing a housing offer for rent. 

```ts
 interface Housing {
    id: string, // 8 hexadecimal digits
    title: string, 
    cover: string, 
    pictures: string[], 
    description: string, 
    host: { name: string, picture: string, }, 
    rating: string, // a number on a 5 scale 
    location: string, 
    equipments: string[], 
    tags: string[],
  }
```

## Mock-up

While waiting for the development of the back end to be completed, we mock it with a [simple JSON file](https://github.com/GoulvenC/GoulvenClech_11_02082021/blob/main/public/data.json).
