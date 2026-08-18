<script setup>
import EnrollmentForm from './EnrollmentForm.vue';

function receiveStudents(student){
  console.log(student.studentName);
  console.log(student.studentID);
  console.log(student.email);
  console.log(student.course);
  console.log(student.yearLevel);
  console.log(student.enrollmentConfirmed);
  console.log(student.reasonEnrollment);
}
</script>
<template>
    <EnrollmentForm 
    :student-name="studentName"
    :student-id="studentID"
    :email="email"
    :course="course"
    :year-level="yearLevel"
    :enrollment-confirmed="enrollmentConfirmed"
    :reason-enrollment="reasonEnrollment"
    @submitStudent="receiveStudents" 
    />
</template>