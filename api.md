# api

## 1. 食材管理

### 1.1 获取食材列表

```typescript
get('ingredients')

200 
[
  {
    id: '1'
    name: '牛肉',
    period: '14',
    unit: 'kg',
    isSeasoning: false,
    channels: [
      {
        name: '步步高超市',
        price: 100
      },
      {
        name: '淘宝',
        url: 'http://www.taobao.com/',
        price: 80
      }
    ]
  }
]
```

### 1.1 录入食材

```typescript
post('ingredients', {
  name: '牛肉',
  period: '14',
  unit: 'g'
  amount: 1000
  channels: [
    {
      name: '步步高超市'，
      price: 100
    },
    {
      name: '淘宝',
      url: 'http://www.taobao.com/',
      price: 80
    }
  ]
})

201
{
  id: '1'
  name: '牛肉',
  period: '14',
  unit: 'kg'
  channels: [
    {
      name: '步步高超市'，
      price: 100
    },
    {
      name: '淘宝',
      url: 'http://www.taobao.com/',
      price: 80
    }
  ]
}

```

### 1.3 修改食材

```typescript
put('ingredients', {
  id: '1'
  name: '牛肉',
  period: '14',
  unit: 'kg'
  channels: [
    {
      name: '步步高超市'，
      price: 100
    },
    {
      name: '淘宝',
      url: 'http://www.taobao.com/',
      price: 80
    }
  ]
})

201
{
  id: '1'
  name: '牛肉',
  period: '14',
  unit: 'kg'
  channels: [
    {
      name: '步步高超市'，
      price: 100
    },
    {
      name: '淘宝',
      url: 'http://www.taobao.com/',
      price: 80
    }
  ]
}
```

## 2. 食谱管理

### 2.1 获取食谱列表

```typescript
get('recipe')

200 
[
  {
    id: '1'
    name: '香菜牛肉',
    url: 'http://www.bilibili.com/',
    text: 'rich text',
    ingredients: [
       {
          id: '1',
          name: '牛肉'
          amount: 250,
          unit: 'g'
       },
       {
         id: '2'，
         name: '香菜'
         amount: 100,
         unit: 'g'
       }
    ]
  }
]
```

 ### 2.2 新增食谱

```typescript
post('recipe'，{
  name: '香菜牛肉',
  url: 'http://www.bilibili.com/',
  text: 'rich text',
  ingredients: [
     {
     	id: '1',
     	amount: 250
     },
     {
       id: '2'，
       amount: 100
     }
  ]
})

201 
{
  id: '1'
  name: '香菜牛肉',
  url: 'http://www.bilibili.com/',
  text: 'rich text',
  ingredients: [
     {
     	id: '1',
        name: '牛肉'
     	amount: 250
     },
     {
       id: '2'，
       name: '香菜'
       amount: 100
     }
  ]
}
```

### 2.3 修改食谱

```typescript
put('recipe'，{
  id: '1',
  name: '香菜牛肉',
  url: 'http://www.bilibili.com/',
  text: 'rich text',
  ingredients: [
     {
     	id: '1',
     	amount: 250
     },
     {
       id: '2'，
       amount: 100
     }
  ]
})

201 
{
  id: '1'
  name: '香菜牛肉',
  url: 'http://www.bilibili.com/',
  text: 'rich text',
  ingredients: [
     {
     	id: '1',
        name: '牛肉'
     	amount: 250,
        unit: 'g'
     },
     {
       id: '2'，
       name: '香菜'
       amount: 100,
       unit: 'g'
     }
  ]
}
```

## 3. 库存管理

### 3.1 获取库存列表

```typescript
get('stock')

200 
[
  {
    id: '1'
    name: '牛肉',
    amount: 1000,
    purchaseDate: '2021/01/01',
    ingredientsId: '1'
  }
]
```

 ### 3.2 新增库存

```typescript
post('stock',{
  ingredientsId: '1',
  amount: 1000
})

201 
{
  id: '1'
  name: '牛肉',
  amount: 1000,
  purchaseDate: '2021/01/01',
  ingredientsId: '1'
}
```

### 3.3 修改库存

```typescript
put('stock',{
  id: '1'
  ingredientsId: '1',
  amount: 1000
})

201 
{
  id: '1'
  name: '牛肉',
  amount: 500,
  purchaseDate: '2021/01/01',
  ingredientsId: '1'
}
```

## 4. 菜单管理

```typescript
enum MealType{
  breakfast,
  lunch,
  dinner
}
enum MealStaus {
  ready,
  used
}
```



### 4.1 获取菜单列表

```typescript
get('menu')
200 
[
  {
    id: '1'
    cookDate: '2021/01/01',
    type: MealType.lunch,
    recipeId: '1',
    status: MealStatus.ready,
    name: '香菜牛肉',
    url: 'http://www.bilibili.com/',
    text: 'rich text',
    ingredients: [
       {
          id: '1',
          name: '牛肉'
          amount: 250,
          unit: 'g',
          channels: [
            {
              name: '步步高超市'，
              price: 100
            },
            {
              name: '淘宝',
              url: 'http://www.taobao.com/',
              price: 80
            }
          ]
       },
       {
         id: '2'，
         name: '香菜'
         amount: 100,
         unit: 'g'.
         channels: [
           {
             name: '步步高超市'，
             price: 100
           },
           {
             name: '淘宝',
             url: 'http://www.taobao.com/',
             price: 80
           }
         ]
       }
    ]
  }
]
```

 ### 4.2 新增菜单

```typescript
post('menu',{
  recipeId: '1',
  cookDate: '2021/01/01',
  type: MealType.lunch
})

201 

  {
    id: '1'
    cookDate: '2021/01/01',
    type: MealType.lunch,
    recipeId: '1',
    status: MealStatus.ready,
    name: '香菜牛肉',
    url: 'http://www.bilibili.com/',
    text: 'rich text',
    ingredients: [
       {
          id: '1',
          name: '牛肉'
          amount: 250,
          unit: 'g',
          channels: [
            {
              name: '步步高超市'，
              price: 100
            },
            {
              name: '淘宝',
              url: 'http://www.taobao.com/',
              price: 80
            }
          ]
       },
       {
         id: '2'，
         name: '香菜'
         amount: 100,
         unit: 'g'.
         channels: [
           {
             name: '步步高超市'，
             price: 100
           },
           {
             name: '淘宝',
             url: 'http://www.taobao.com/',
             price: 80
           }
         ]
       }
    ]
  }
```

### 4.3 修改菜单

```typescript
put('menu',{
  id: '1',
  recipeId: '1',
  time: '2021/01/01',
  type: MealType.lunch,
  status: MealStatus.used,
})

201 

 {
    id: '1'
    cookDate: '2021/01/01',
    type: MealType.lunch,
    recipeId: '1',
    status: MealStatus.used,
    name: '香菜牛肉',
    url: 'http://www.bilibili.com/',
    text: 'rich text',
    ingredients: [
       {
          id: '1',
          name: '牛肉'
          amount: 250,
          unit: 'g',
          channels: [
            {
              name: '步步高超市'，
              price: 100
            },
            {
              name: '淘宝',
              url: 'http://www.taobao.com/',
              price: 80
            }
          ]
       },
       {
         id: '2'，
         name: '香菜'
         amount: 100,
         unit: 'g'.
         channels: [
           {
             name: '步步高超市'，
             price: 100
           },
           {
             name: '淘宝',
             url: 'http://www.taobao.com/',
             price: 80
           }
         ]
       }
    ]
  }
```

### 4.4   通过购物单购买食材

```typescript
put('shopping',[
  {
    id: '1',
    amount: 1000
  }
])

201

success
```

### 4.5 执行菜单

```typescript
put('menu/cook',{
  id: '1',
  ingredients: [
    {
      id: '1',
      amount: 1000
    },
    {
      id: '2',
      amount: 200
    }
  ]
})

201 

success
```

