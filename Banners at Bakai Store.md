Предложения:
1. pinned?: boolean
2. `promotion: number` → да, лучше сделать `promotions: string[]` или `promotionIds: number[]`, чтобы можно было фильтровать по нескольким акциям. Сейчас «1 или ничего» не масштабируется.
3. Возможность быстро искать и добавлять товары — ключевой UX момент.

## UI admin panel
- В боковой панели есть разделы:
	- Баннеры
	- Витрины
	- Коллекции
- Либо, в боковой панели есть один раздел Баннеры. Внутри таблисты из
	- Баннеры
	- Витрины
	- Коллекции
- Внутри Баннеры, витрины, коллекции — показывает список. 
	- Прямо как товары, можно их 
		- редактировать, 
		- просмотреть, 
		- удалить.
	- Есть также кнопка создать у каждой страницы (баннер, витрина, коллекция)

- Отдельные страницы для создания: баннер, витрина, коллекция
**Баннер**:
	- Название
	- Описание
	- Картинка
	- Порядок на странице
	- Тип баннера, тут выборка из:
		- Внешняя ссылка
		- Витрина
		- Коллекция
		- Лендинг (пока что нет, опционально)
	- В зависимости от выбора **типа** появляется поле:
		- Внешняя ссылка --- просто поле для ссылки
		- Витрина --- select (если нет нужного, то внизу кнопка создать)
		- Коллекция --- select (если нет нужного, то внизу кнопка создать)
		- (?) Лендинг --- select (если нет нужного, то внизу кнопка создать)
			- По сути это та же витрина, но с доп полями для текста
			- Позже можно сделать добавить markup чтобы текст прописывать
	- Активный - да \ нет

При создании витрины или коллекции:
- редирект на страницу создания
- после создания редирект обратно к баннеру
- возврат с id
- Можно временно хранить draft баннера в фронте/localStorage, чтобы не потерялись введённые данные.

---------------------------------------------
**Витрина**
	- Название
	- Описание
	- Slug --- будет формироваться от названия
	- endpoint --- немного непонятно для чего
	- queryString --- пока что возможно лишнее
	- Порядок на странице
	- showInMainPage --- да\нет
	- Активный - да \ нет
	- Фильтры:
		- Это несколько полей select:
			- Категории
			- Брэнды
			- Компании
			- Выборка мин и макс цены
			- Есть\нет акции
			- Сортировать по 
				- популярное
				- дорогие
				- дешевые
			- лимит --- сколько всего товаров показать в данной витрине
				- если такое реализовано

----------------------------------------------------------------------
**Коллекции**
	- Название
	- Описание
	- Slug --- будет формироваться от названия
	- Вот тут будет уже сложно
		- Тут нужно подумать, как надо сделать. 
		- Потому что это выбор многих продуктов.
	- Порядок на странице
	- Активный - да \ нет
	- showInMainPage --- да\нет


Пример от чатГПТ для коллекции выбора товаров:
![[Снимок экрана 2025-09-25 в 17.21.31.png|500]]
![[Снимок экрана 2025-09-25 в 17.24.00.png|500]]


-----------------------------------------------------------------
## План API
### Banner
``` 
enum BannerType {
	BIG = "big",
	SMALL = "small"
}
  
enum ActionType {
	EXTERNAL = "external",
	SHOWCASE = "showcase",
	COLLECTION = "collection",
	LANDING = "landing"
}

type ActionPayload =
	| { url: string } // EXTERNAL
	| { showcaseId: string } // SHOWCASE
	| { collectionId: string } // COLLECTION
	| { landingId: string }; // LANDING

interface Banner {
	id: string;
	title: string;
	description: string;
	mediaUrl: string;
	sortOrder: number;
	type: typeof BannerType;
	actionType: ActionType,
	actionPayload: ActionPayload
	isActive: boolean;
	createdAt: string; // timestamp
	updatedAt: string; // timestamp
}
  
// GET /banners
// GET /banners/:id
// POST /banners (создать)
// PATCH/PUT /banners/:id (редактировать)
// DELETE /banners/:id (удалить)
```

### Showcase
```
enum OrderBy {
	POPULAR = "popular",
	PRICE_ASC = "priceAsc",
	PRICE_DESC = "priceDesc",
}

interface ShowcaseFilters {
	categories: string[], // category_ids
	brands: string[], // brand_ids
	companies: string[], // company_ids
	promotion: number, // ?? почему тут либо 1, либо ничего????
	priceRange: [number, number], // [min_price, max_price]
	sort: typeof OrderBy, // order_by
	limit: number
}

interface Showcase {
	id: string;
	title: string;
	slug: string;
	endpoint: string;
	queryString: string;
	isActive: boolean;
	priority: number;
	showInMainPage: boolean;
	createdAt: string; // timestamp
	updatedAt: string; // timestamp
	filters: ShowcaseFilters
}

// GET /showcases (все витрины)
// GET /showcases/:id
// GET /showcases/:id/products
// POST /showcases (создать)
// PUT /showcases/:id (редактировать)
// DELETE /showcases/:id (удалить)
```

### Collection
```
interface Collection {
	id: string;
	title: string;
	slug: string;
	description: string;
	products: string[] // product ids
	priority: number;
	isActive: boolean;
	showInMainPage: boolean;
	createdAt: string; // timestamp
	updatedAt: string; // timestamp
}

// GET /collections (все коллекции)
// GET /collections/:id
// GET /collections/:id/products
// POST /collections (создать)
// PUT /collections/:id (редактировать)
// DELETE /collections/:id (удалить)
```

