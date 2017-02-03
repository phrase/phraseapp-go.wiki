Example usage of the phraseapp-go library to upload files why do not use a translation format to PhraseApp. The filename will be used for the key name and the content for the translation.

Usage: `go run main.go --dir <path_to_directory> --access-token <access_token> --project-id <project_id> --locale-id <locale_id`

```
package main

import (
	"flag"
	"io/ioutil"
	"log"
	"os"

	"fmt"

	"github.com/phrase/phraseapp-go/phraseapp"
)

func main() {
	dirPtr := flag.String("dir", "", "Path to the directory to upload files")
	tokenPtr := flag.String("access-token", "", "API access token")
	projectPtr := flag.String("project-id", "", "ID of the project to upload translations")
	localePtr := flag.String("locale-id", "", "ID of the locale in the project")
	flag.Parse()

	if *dirPtr == "" || *tokenPtr == "" || *projectPtr == "" || *localePtr == "" {
		flag.PrintDefaults()
		os.Exit(1)
	}

	credentials := phraseapp.Credentials{
		Host:  "https://api.phraseapp.com",
		Token: *tokenPtr,
	}

	err := uploadFiles(*dirPtr, credentials, *projectPtr, *localePtr)

	if err != nil {
		log.Fatal(err.Error())
	}
}

func uploadFiles(uploadDir string, credentials phraseapp.Credentials, projectID string, localeID string) error {
	client := phraseapp.Client{
		Credentials: credentials,
	}

	files, err := readUploadDir(uploadDir)

	if err != nil {
		return err
	}

	for name, content := range files {
		// Create key
		keyParams := phraseapp.TranslationKeyParams{
			Name: &name,
		}

		keyDetails, err := client.KeyCreate(projectID, &keyParams)

		if err != nil {
			return err
		}

		// Create translation
		translationParams := phraseapp.TranslationParams{
			KeyID:    &keyDetails.ID,
			LocaleID: &localeID,
			Content:  &content,
		}

		_, err = client.TranslationCreate(projectID, &translationParams)

		if err != nil {
			return err
		}

		fmt.Printf("Uploaded: %s\n", name)
	}

	return nil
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
```