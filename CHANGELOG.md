# Changelog

All notable changes to ASSESSIQ will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Comprehensive GitHub documentation suite
- README.md with features overview and quick start
- SETUP.md with detailed installation guide
- FEATURES.md describing all features
- ARCHITECTURE.md with technical documentation
- API.md with complete endpoint documentation
- CONTRIBUTING.md with contribution guidelines
- TROUBLESHOOTING.md with common issues
- CHANGELOG.md (this file)

### Changed
- Improved dashboard UI with 3-step process visualization
- Enhanced role selection interface with better search functionality
- Updated resume analysis feedback generation using FLAN-T5

### Fixed
- Question shuffling on interview retry
- Aptitude test randomization on each attempt
- Session data persistence for role selection

---

## [1.0.0] - 2026-04-09

### Added - Core Features

#### Authentication & User Management
- User registration with email validation
- Secure login with password hashing (werkzeug)
- Session-based authentication
- User role management (candidate, recruiter, admin)

#### Candidate Features
- **Role Selection**: 37+ tech roles across multiple categories
- **Resume Upload & Analysis**:
  - Multi-format support (PDF, DOCX, TXT)
  - ATS score calculation (0-100)
  - Skill extraction and matching
  - AI-generated feedback using FLAN-T5
  - Role-specific suggestions
- **Interview Module**:
  - Role-specific interview questions
  - Real-time emotion detection (DeepFace)
  - Answer recording and submission
  - Performance scoring and analytics
  - Interview results dashboard
  - Retry functionality with new questions
- **Aptitude Tests**:
  - General Aptitude (20 questions)
  - Logical Reasoning (10 questions)
  - Question randomization on each attempt
  - Results with detailed breakdown
  - Retry functionality

#### Admin Features
- **Dashboard**: High-level analytics and statistics
- **User Management**: View and manage candidates
- **Interview Monitoring**: Track all interviews and performance
- **Meeting Management**: Create and manage video interviews
- **Analytics**: Track hiring metrics

#### Technical Features
- Modern responsive UI with Bootstrap 5
- Glass-morphism design system
- Dark/Light theme support with auto-detection
- Theme persistence via localStorage
- ResumefulL and comprehensive CSS variable system
- Client-side state management with sessionStorage
- Real-time features via WebSocket (Flask-SocketIO)

### Technical Stack
- **Backend**: Flask 2.3+ with Python 3.8+
- **Frontend**: Bootstrap 5, Jinja2, Vanilla JavaScript
- **Database**: SQLite3 with ORM support
- **AI/ML**:
  - FLAN-T5 for resume feedback generation
  - DeepFace for emotion detection
  - scikit-learn TF-IDF for resume analysis
  - OpenCV for video processing
- **Security**: Werkzeug password hashing, session management, CSRF protection

### File Structure
```
assessiq/
├── app.py (main Flask application)
├── train.py (model training)
├── templates/ (19 Jinja2 templates)
├── static/ (CSS, JavaScript, images)
├── models/ (pre-trained AI models)
├── uploads/ (user-uploaded files)
├── questions.json (interview questions)
├── aptitude_questions.json (aptitude tests)
└── answer.json (answer verification)
```

### Documentation
- Comprehensive README.md
- Installation guide (SETUP.md)
- API documentation
- Architecture overview
- Contributing guidelines
- Troubleshooting guide

### Security Features
- Password hashing with salt
- Session-based authentication
- CSRF token protection
- SQL injection prevention
- XSS protection via template auto-escaping
- Secure file upload validation

### Performance Features
- Model caching (FLAN-T5, DeepFace)
- Efficient database queries
- Lazy loading of components
- Minified static assets
- Browser caching strategies

### Known Limitations
- Development server (Flask) limited to ~10 concurrent users
- Emotion detection requires camera access
- Models download on first use (~500MB)
- SQLite suitable for small to medium deployments

### Migration from Previous Versions
First release - no migrations needed

---

## Roadmap

### v1.1.0 (Planned)
- [ ] Live video recording and playback
- [ ] Email notifications for test results
- [ ] Achievement badges
- [ ] Interview scheduling system
- [ ] Candidate progress dashboard
- [ ] Performance trends and analytics

### v1.2.0 (Planned)
- [ ] Integration with job boards
- [ ] Advanced filtering and search
- [ ] Custom interview templates
- [ ] Multi-language support
- [ ] API rate limiting and monitoring

### v1.3.0 (Planned)
- [ ] Mobile app (React Native)
- [ ] Real-time collaboration features
- [ ] AI-powered interview mockups
- [ ] Learning resources and tutorials
- [ ] Certification programs

### v2.0.0 (Planned)
- [ ] Microservices architecture
- [ ] Distributed interview processing
- [ ] Machine learning model improvements
- [ ] Enterprise features
- [ ] Advanced analytics and reporting

---

## Versioning

### Semantic Versioning

ASSESSIQ follows Semantic Versioning (MAJOR.MINOR.PATCH):

- **MAJOR**: Incompatible API changes
- **MINOR**: New features (backward compatible)
- **PATCH**: Bug fixes (backward compatible)

### Release Cycle

- **Patch Releases**: Weekly (bug fixes, minor improvements)
- **Minor Releases**: Monthly (new features)
- **Major Releases**: Quarterly (major upgrades)

---

## Release Notes Template

### Template for Future Releases
```
## [X.Y.Z] - YYYY-MM-DD

### Added
- New feature description

### Changed
- Improvement description

### Fixed
- Bug fix description

### Deprecated
- Feature to be removed in future version

### Removed
- Feature removed in this version

### Security
- Security fix description
```

---

## Support

### Reporting Issues
- Report bugs on GitHub Issues
- Include version number, OS, and steps to reproduce
- Check existing issues first to avoid duplicates

### Getting Help
- Read [TROUBLESHOOTING.md](TROUBLESHOOTING.md)
- Check [GitHub Discussions](https://github.com/yourusername/assessiq/discussions)
- Review [API.md](API.md) for API questions

### Contributing
- See [CONTRIBUTING.md](CONTRIBUTING.md)
- Follow commit message conventions
- Keep PRs focused on single feature/fix

---

## Credits

### Contributors
We thank all contributors and the open-source community:
- FLAN-T5 by Google (transformers)
- DeepFace by Kairos Research
- Bootstrap team
- Flask/Werkzeug developers
- All community members

### Technologies Used
- [Flask](https://flask.palletsprojects.com/)
- [Bootstrap](https://getbootstrap.com/)
- [Transformers](https://huggingface.co/transformers/)
- [DeepFace](https://github.com/serengp/deepface)
- [scikit-learn](https://scikit-learn.org/)
- [OpenCV](https://opencv.org/)

---

## License

ASSESSIQ is licensed under the MIT License - see [LICENSE](LICENSE) file for details.

---

<div align="center">

**Version 1.0.0** 🚀

[View All Releases](https://github.com/yourusername/assessiq/releases)

[Back to README](README.md)

</div>
