Нужно скопировать и вставить стандартный конструктор контроллера заменив при этом стандартные классы модели и классы текущей модели. Далее следует создавать методы соответствующие action. Они возвращают ответ генератора View. Также в action происходит манипуляция с моделью.
<br />
`public ProjectController(String route, String headers) {`<br />
		`super(route, headers);`<br />
		`//this.model = (ProjectModel) this.model;`<br />
		`this.projectModel = (ProjectModel) this.model;`<br />
		`this.projectData = (ProjectData) this.modelData;`<br />
	`}`<br />

`	public String index() {`<br />
		`return this.response = getGeneratedView();`<br />
	`}`<br />