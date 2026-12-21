class Student:
    def __init__(self,stuID, stuName, department):
        self.stuID = stuID
        self.stuName = stuName
        self.department = department

class ugStudent(Student):
    def __init__(self, stuID, stuName, department, semester, cgpa):
        super().__init__(stuID, stuName, department)
        self.semester = semester
        self.cgpa = cgpa;

    def display(self):
        print("Student ID:",self.stuID)
        print("Student Name: ",self.stuName)
        print("Department:",self.department)
        print("Semester:",self.semester)
        print("CGPA:",self.cgpa)

class pgStudent(Student):
    def __init__(self, stuID, stuName, department, specialization, researchTopic):
        super().__init__(stuID, stuName, department)
        self.specialization = specialization
        self.researchTopic = researchTopic
    
    def display(self):
            print("Student ID:",self.stuID)
            print("Student Name: ",self.stuName)
            print("Department:",self.department)
            print("specialization:",self.specialization)
            print("researchTopic:",self.researchTopic)

u = ugStudent(101,"Jeevan","Btech",3,9.5)
u.display()
print()

p = pgStudent(102,"Jawan","Btech","ECE","CAO")

p.display()




    

