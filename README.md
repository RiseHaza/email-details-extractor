[Email Details Extractor](https://apify.com/madurapradeep/email-details-extractor?fpr=data)

# Email Insights Extractor

## Overview

The **Email Insights Extractor** is a powerful tool designed to extract valuable details from email addresses. It provides key information such as names, birth dates, and alternative name suggestions, making it an essential tool for businesses seeking to enhance their email-based insights.

## What Do You Get?

- **Extracted Details**: For each email address, get the name, birth year, birth month, and birthdate.
- **Alternative Names**: Get suggestions for possible alternative names based on the email address.
- **API Integration**: Easily integrate with other systems through our API.

## Features

- **Comprehensive Extraction**: Retrieves a range of details from a single email address.
- **Name Suggestions**: Offers alternative names to help with data matching and verification.
- **User-Friendly API**: Simple API endpoints for easy integration.

## Note

The details are extracted using powerful AI with a success rate of over 75%. However, it is important to note that there is no guarantee of 100% accuracy. The order of first and last names might vary, as writing patterns can differ from country to country.

## How It Works

1. **Input**: Provide an email address as input.
2. **Processing**: The application processes the email to extract details and suggest alternative names.
3. **Output**: Receive a structured response with extracted details and name suggestions.

### Example Input

```
{"email":"johndo19890120@gmail.com"}
```

## Example Output

```
{
    "name": "John Doe"
    "otherNames": ["John Donald", "Doe John"],
    "birthYear": 1989,
    "birthMonth": 01,
    "birthDate": 20
}
```