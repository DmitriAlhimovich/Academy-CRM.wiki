Original version of the Edit method:
`[HttpGet]
        public IActionResult Edit(int? id, int? courseId)
        {
            StudentGroupModel model;
            if (id.HasValue)
            {
                var group = _groupService.GetById(id.Value);
                model = _mapper.Map<StudentGroupModel>(group);
                model.Students =_mapper.Map<IEnumerable<StudentModel>>(group.Students);
            }
            else
            {
                if (!courseId.HasValue)
                    throw new ArgumentNullException($"{nameof(courseId)} should have value for group creation");

                model = new StudentGroupModel
                {
                    CourseId = courseId,
                    Students = _mapper.Map<IEnumerable<StudentModel>>(
                        _requestService.GetStudentsByCourse(courseId.Value))
                };
            }

            ViewBag.Teachers = _mapper.Map<IEnumerable<TeacherModel>>(_teacherService.GetAll());
            ViewBag.Courses = _mapper.Map<IEnumerable<CourseModel>>(_courseService.GetAll());
            ViewBag.IsAdmin = HttpContext.User.IsInRole("admin");

            return View(model);
        }`
