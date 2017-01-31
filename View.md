Нужно создавать в классе view методы с таким же названием как actions из соответствующего контроллера. Эти методы формируют результат(html страницу) которые возвращает action контроллера.<br /><br />
`	public String page01() {`<br />
		`try {`<br />
			`return readFile("src/Views/Project/" + "page01" + ".html", Charset.forName("UTF-8"));`<br />
		`} catch (IOException e) {`<br />
			`e.printStackTrace();`<br />
		`}`<br />
		`return "";`<br />
	`}`<br />
Вы можете сгенерировать html страницу с помощью стандартных методов view, либо открыв html файл.