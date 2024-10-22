Endpoints
GET /api/articles
Description: Fetch all articles.
Parameters:
status (optional): Filter articles by status (pending, approved, rejected).
Response:
json
Copy code
[
  {
    "id": "123",
    "title": "Example Article",
    "status": "approved"
  }
]
POST /api/articles/report/:articleId
Description: Report an article by its ID.
Request Body:
json
Copy code
{
  "reason": "Spam or misleading content"
}
Response:
json
Copy code
{
  "message": "Report successfully submitted."
}
POST /api/articles
Description: Submit a new article.
Request Body:
json
Copy code
{
  "JournalName": "Example Journal",
  "Authors": ["Author 1", "Author 2"],
  "PubYear": "2024",
  "Volume": "10",
  "Number": "2",
  "Pages": "100-110",
  "Link": "http://example.com",
  "SEPractice": "Agile",
  "Perspective": "Support",
  "Summary": "This article explores agile development."
}
Response:
json
Copy code
{
  "message": "Article successfully submitted."
}