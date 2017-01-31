У всех моделей должно быть поле Data, который по своей структуре соответствует JSON файлу или таблице в базе данных.
`public ProjectData modelData;`


 Приводим поле modelDAta родительского класса Model к текущему формату данных Data

`public ProjectModel() {`<br />
		`super()`<br />
		`this.modelData = (ProjectData) this.data;`<br />
	`}`<br />
Так же вы можете определять методы модели описывающие ее бизнес логику

`	public boolean addProject(String title, String names, String year, String source) {` <br />
		`ProjectData.ProjectDataItem pdi = this.modelData.new ProjectDataItem();` <br />
		`pdi.title = title;`<br />
		`pdi.names = names;`<br />
		`pdi.year = year;`<br />
		`pdi.source = source;`<br />
		`return this.modelData.projects.add(pdi);`<br />
	`}`