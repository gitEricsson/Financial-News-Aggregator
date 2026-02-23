# Contributing to Financial News Aggregator

Thank you for your interest in contributing! We welcome all contributions, whether they're bug fixes, feature enhancements, documentation improvements, or new ideas.

## Getting Started

1. **Fork the repository** on GitHub
2. **Clone your fork** locally:
   ```bash
   git clone https://github.com/yourusername/financial-news-aggregator.git
   cd financial-news-aggregator
   ```
3. **Create a virtual environment**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```
4. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```
5. **Create a feature branch**:
   ```bash
   git checkout -b feature/your-feature-name
   ```

## Development Workflow

### Code Style

- Follow [PEP 8](https://pep8.org/) conventions
- Use meaningful variable names
- Add docstrings to functions and classes
- Aim for functions under 50 lines
- Comment complex logic

Example:

```python
def parse_relative_date(date_str: str) -> str:
    """
    Convert Google's relative dates to ISO format dates.

    Args:
        date_str (str): Relative date string (e.g., "2 days ago")

    Returns:
        str: Date in YYYY-MM-DD format or original string if parse fails

    Raises:
        None (returns original string on error instead)
    """
    # Implementation...
```

### Testing

- Test your changes locally before submitting
- Include error cases in your mental testing
- Verify proxy rotation works
- Test with edge cases (missing HTML elements, formatting differences)

```bash
# Manual testing example:
python -c "from scraper import scrape_google_news; scrape_google_news('AAPL', '2024-01-01', '2024-01-31', 1)"
```

### Commits

- Write clear, descriptive commit messages
- Use present tense ("Fix bug" not "Fixed bug")
- Reference issues when applicable (#123)
- Keep commits focused (one feature per commit)

```bash
# Good commit messages:
git commit -m "Add Spanish date parsing support"
git commit -m "Fix HTML parsing for missing date elements (fixes #42)"
git commit -m "Optimize proxy validation with caching"

# Bad commit messages:
git commit -m "Update stuff"
git commit -m "Various fixes and improvements"
```

## Types of Contributions

### 1. Bug Fixes

- Search existing issues to avoid duplicates
- Create a new issue if needed
- Reference the issue in your PR
- Include a test case that reproduces the bug

### 2. Feature Enhancements

- Start with an issue discussion first
- Outline the feature and expected behavior
- Consider backward compatibility
- Add documentation and examples

**Suggested Features:**

- Parallel ticker processing (ThreadPoolExecutor)
- Database backend (SQLite/PostgreSQL)
- Sentiment analysis integration
- Real-time update scheduling
- API endpoint for querying results
- Caching layer for deduplication

### 3. Documentation

- Fix typos and clarity issues
- Improve code examples
- Add troubleshooting guides
- Update API documentation
- Create tutorial notebooks

### 4. Performance Improvements

- Profile code for bottlenecks
- Benchmark improvements
- Document performance impact
- Include test cases

## Submitting Changes

### Pull Request Process

1. **Ensure tests pass** and code quality is high
2. **Update documentation** if needed (README.md, docstrings)
3. **Create a pull request** with a clear title and description:

   ```
   Title: Add multi-language date parsing for Portuguese

   Description:
   - Adds support for Portuguese date formats (e.g., "há 2 dias")
   - Updates parse_relative_date() function with PT month mappings
   - Includes tests for edge cases (plural forms, abbreviations)
   - Closes #45
   ```

4. **Link related issues** using `#issue_number`
5. **Wait for review** (usually 2-5 business days)
6. **Address feedback** with additional commits
7. **Squash commits** if requested (before merge)

### PR Guidelines

- Reference the issue you're fixing: "Fixes #123"
- Describe what changed and why
- Include before/after examples if applicable
- Check for merge conflicts before submitting
- Ensure branch is up-to-date with main

## Code Review

All submissions require at least one review. We look for:

- ✅ Code quality and style compliance
- ✅ No breaking changes without discussion
- ✅ Tests/examples for new functionality
- ✅ Documentation updates
- ✅ Performance impact analysis (if relevant)
- ✅ Security implications (especially for scraping/proxies)

## Standards

### Security

- **Never commit API keys or credentials** (use `.env` or environment variables)
- **Validate all user inputs** (URLs, dates, ticker symbols)
- **Respect rate limits** and robots.txt
- **Use HTTPS** for all external requests
- **Log security events** (failed proxy validation, suspicious patterns)

### Performance

- Keep requests under 10 seconds
- Minimize memory footprint
- Cache results when appropriate
- Profile before optimizing

### Ethics

- Respect website terms of service
- Don't overload servers
- Provide attribution
- Consider impact on target websites
- Use official APIs when available

## Questions?

- Check existing issues and discussions
- Review the README.md Troubleshooting section
- Ask in a new GitHub Discussion

## Recognized Contributors

We maintain a history of significant contributors. Thank you for making this project better!

## Pull Request Checklist

Before submitting, ensure:

- [ ] Code follows PEP 8 style guide
- [ ] Self-reviewed the code for obvious errors
- [ ] Added/updated docstrings and comments
- [ ] Updated README.md if needed
- [ ] Tested changes locally
- [ ] No new warnings generated
- [ ] Linked related issues
- [ ] Branch is up-to-date with main
- [ ] No merge conflicts
- [ ] Commit messages are clear and descriptive

## Code of Conduct

- Be respectful and inclusive
- Welcome diverse perspectives
- Provide constructive feedback
- Report inappropriate behavior to maintainers

## Need Help?

- 📖 Read the [README.md](README.md)
- 🐛 Check [GitHub Issues](https://github.com/yourusername/financial-news-aggregator/issues)
- 💬 Start a [GitHub Discussion](https://github.com/yourusername/financial-news-aggregator/discussions)

---

**Thank you for contributing!** 🎉
