package main

import (
	"fmt"
	"html/template"
	"io/ioutil"
	"os"
	"path/filepath"
	"strings"

	"github.com/russross/blackfriday/v2"
)

type Post struct {
	Title string
	Body  template.HTML
}

func loadMarkdownFiles(dir string) ([]Post, error) {
	var posts []Post

	files, err := ioutil.ReadDir(dir)
	if err != nil {
		return nil, err
	}

	for _, file := range files {
		if strings.HasSuffix(file.Name(), ".md") {
			content, _ := ioutil.ReadFile(filepath.Join(dir, file.Name()))
			html := blackfriday.Run(content)
			title := strings.TrimSuffix(file.Name(), ".md")
			posts = append(posts, Post{Title: title, Body: template.HTML(html)})
		}
	}
	return posts, nil
}

func renderPosts(posts []Post, outputDir string) {
	tmpl := template.Must(template.New("post").Parse(`
	<!DOCTYPE html>
	<html>
	<head>
		<meta charset="UTF-8">
		<title>{{ .Title }}</title>
	</head>
	<body>
		<h1>{{ .Title }}</h1>
		<div>{{ .Body }}</div>
	</body>
	</html>
	`))

	os.MkdirAll(outputDir, os.ModePerm)

	for _, post := range posts {
		f, _ := os.Create(filepath.Join(outputDir, post.Title+".html"))
		tmpl.Execute(f, post)
		f.Close()
	}
}

func main() {
	inputDir := "posts"
	outputDir := "public"

	posts, err := loadMarkdownFiles(inputDir)
	if err != nil {
		fmt.Println("Error:", err)
		return
	}

	renderPosts(posts, outputDir)
	fmt.Println("Blog generated into:", outputDir)
}
