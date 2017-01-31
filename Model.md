У всех моделей должно быть поле Data, который по своей структуре соответствует JSON файлу или таблице в базе данных.
`public ProjectData modelData;`


 Приводим поле modelDAta родительского класса Model к текущему формату данных Data

`public ProjectModel() {
		super()
		this.modelData = (ProjectData) this.data;
	}`

Так же вы можете определять методы модели описывающие ее бизнес логику

`	public boolean addProject(String title, String names, String year, String source) {`
		`ProjectData.ProjectDataItem pdi = this.modelData.new ProjectDataItem();`
		`pdi.title = title;`
		`pdi.names = names;`
		`pdi.year = year;`
		`pdi.source = source;`
		`return this.modelData.projects.add(pdi);`
	`}`