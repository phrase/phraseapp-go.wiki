Example usage of the phraseapp-go library to upload files why do not use a translation format to PhraseApp. The filename will be used for the key name and the content for the translation.

Usage: `go run sync-files.go --dir <path_to_directory>`

```go
package main

import (
	"errors"
	"flag"
	"io/ioutil"
	"log"
	"os"

	"encoding/json"

	"fmt"

	"github.com/phrase/phraseapp-go/phraseapp"
)

func main() {
	err := parseUploadInfo()

	if err != nil {
		log.Fatal(err.Error())
	}
}

func parseUploadInfo() error {
	dirPtr := flag.String("dir", "", "Path to the directory to upload files")
	tokenPtr := flag.String("access-token", "", "API access token")
	projectPtr := flag.String("project-id", "", "ID of the project to upload translations")
	localePtr := flag.String("locale-id", "", "ID of the locale in the project")
	flag.Parse()

	uploadDir, err := getUploadDir(*dirPtr)
	if err != nil {
		return err
	}

	var client *phraseapp.Client
	client, err = getClient(*tokenPtr)
	if err != nil {
		return err
	}

	var projectID string
	projectID, err = getProjectID(client, *projectPtr)
	if err != nil {
		return err
	}

	var localeID string
	localeID, err = getLocaleID(client, projectID, *localePtr)
	if err != nil {
		return err
	}

	return uploadFiles(client, uploadDir, projectID, localeID)
}

func getUploadDir(dir string) (string, error) {
	if dir == "" {
		return "", errors.New("Please specify an upload directory")
	}

	return dir, nil
}

func getClient(token string) (*phraseapp.Client, error) {
	if token == "" {
		fmt.Println("Please enter your access token:")
		fmt.Scanln(&token)

		if token == "" {
			return nil, errors.New("Token cannot be empty")
		}
	}

	credentials := phraseapp.Credentials{
		Host:  "https://api.phraseapp.com",
		Token: token,
	}

	client := phraseapp.Client{
		Credentials: credentials,
	}

	return &client, nil
}

func getProjectID(client *phraseapp.Client, projectID string) (string, error) {
	if projectID == "" {
		projects, err := client.ProjectsList(1, 100)
		if err != nil {
			return "", err
		}

		if len(projects) == 0 {
			return "", errors.New("No projects available")
		}

		fmt.Println("\nSelect a project:")
		for i, p := range projects {
			fmt.Printf("%d: %s\n", i, p.Name)
		}

		var selection int
		_, err = fmt.Scanf("%d", &selection)
		if err != nil {
			return "", err
		}

		if selection >= len(projects) || selection < 0 {
			return "", errors.New("Project selection not valid")
		}

		projectID = projects[selection].ID
	}

	return projectID, nil
}

func getLocaleID(client *phraseapp.Client, projectID string, localeID string) (string, error) {
	if localeID == "" {
		locales, err := client.LocalesList(projectID, 1, 100)
		if err != nil {
			return "", err
		}

		if len(locales) == 0 {
			return "", errors.New("Project contains no locales")
		}

		fmt.Println("\nSelect a locale:")
		for i, l := range locales {
			fmt.Printf("%d: %s\n", i, l.Name)
		}

		var selection int
		_, err = fmt.Scanf("%d", &selection)
		if err != nil {
			return "", err
		}

		if selection >= len(locales) || selection < 0 {
			return "", errors.New("Locale selection not valid")
		}

		localeID = locales[selection].ID
	}

	return localeID, nil
}

func uploadFiles(client *phraseapp.Client, uploadDir string, projectID string, localeID string) error {
	files, err := readUploadDir(uploadDir)

	if err != nil {
		return err
	}

	return createUpload(client, projectID, localeID, files)
}

func readUploadDir(uploadDir string) (map[string]string, error) {
	dirItems, err := ioutil.ReadDir(uploadDir)

	if err != nil {
		return nil, err
	}

	files := make(map[string]string)

	for _, f := range dirItems {
		if f.IsDir() {
			continue
		}
		name := f.Name()
		path := uploadDir + "/" + name
		data, err := ioutil.ReadFile(path)

		if err != nil {
			return files, err
		}

		content := string(data)
		files[name] = content
	}

	return files, nil
}

func createUpload(client *phraseapp.Client, projectID string, localeID string, translations map[string]string) error {
	uploadJSON, err := json.Marshal(translations)
	if err != nil {
		return err
	}

	fileName := "tmp.json"
	err = ioutil.WriteFile(fileName, uploadJSON, 0644)

	if err != nil {
		return err
	}

	fileFormat := "simple_json"
	updateTranslations := true

	uploadParams := phraseapp.UploadParams{
		File:               &fileName,
		LocaleID:           &localeID,
		FileFormat:         &fileFormat,
		UpdateTranslations: &updateTranslations,
	}
	_, err = client.UploadCreate(projectID, &uploadParams)

	os.Remove(fileName)

	if err != nil {
		return err
	}

	printUploadedFiles(translations)

	return nil
}

func printUploadedFiles(translations map[string]string) {
	fmt.Println("\nUploaded files:")
	for key := range translations {
		fmt.Println(key)
	}
}
```