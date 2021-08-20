Original version of the Edit method:
```csharp
        [HttpGet]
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
        }
```

It looks a little bit confusing.
I decided to split it into 2 separate methods for 2 cases:
1. Create new group
2. Edit existing group

As a result, we get the following code:
```csharp
        [HttpGet]
        public IActionResult Create(int courseId)
        {
            var model = new StudentGroupModel
            {
                CourseId = courseId,
                Students = _mapper.Map<IEnumerable<StudentModel>>(_requestService.GetStudentsRequestedForCourse(courseId))
            };

            FillTeachersAndCourses();

            return View("Edit", model);
        }

        [HttpGet]
        public IActionResult Edit(int id)
        {
            var model = _mapper.Map<StudentGroupModel>(_groupService.GetById(id));
            FillTeachersAndCourses();
            return View(model);
        }

        private void FillTeachersAndCourses()
        {
            ViewBag.Teachers = _mapper.Map<IEnumerable<TeacherModel>>(_teacherService.GetAll());
            ViewBag.Courses = _mapper.Map<IEnumerable<CourseModel>>(_courseService.GetAll());
        }
```
Also I had to edit the link (Create new group button) on Course page in accordance with new controller's method:
```csharp
<a class="btn btn-success" asp-controller="StudentGroups" asp-action="Create" asp-route-courseId="@Model.Id">Create New Group</a>
```
