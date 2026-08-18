    <script setup>
    import { ref } from 'vue';

    defineProps({
    studentName: String,
    studentID: String,
    email: String,
    course: String,
    yearLevel: String,
    enrollmentConfirmed: Boolean,
    reasonEnrollment: String
    });

    const emit = defineEmits(['submitStudent']);

    const studentName = ref('');
    const studentID = ref('');
    const email = ref('');
    const course = ref('');
    const yearLevel = ref('');
    const enrollmentConfirmed = ref(false);
    const reasonEnrollment = ref('');

    function submitStudent() {
        emit('submitStudent', {
            studentName: studentName.value,
            studentID: studentID.value,
            email: email.value,
            course: course.value,
            yearLevel: yearLevel.value,
            enrollmentConfirmed: enrollmentConfirmed.value,
            reasonEnrollment: reasonEnrollment.value
            //Gikuha values sa submit ni Sir lain pd akong gam an lain nga naa namay inputs
        })
    }
    </script>

    <template>
        <form @submit.prevent="submitStudent">
            <input 
            v-model="studentName" 
            type="text"
            placeholder="Enter student name" 
            required
            />
            <br>
            <input 
            v-model="studentID"
            type="text"
            placeholder="Enter student ID" 
            required
            />
            <br>
            <input 
            v-model="email"
            type="email"
            placeholder="Email" 
            required
            />
            <br>
            <label for="course">Course:</label>
            <select v-model="course">
            <option>BSIT</option>
            <option>BSCS</option>
            <option>BSIS</option>
            </select>
            <br>

            <label>Year Level:</label>
            <input 
            v-model="yearLevel"
            type="radio"
            value="1st Year"
            /> 1st Year
            <input 
            v-model="yearLevel"
            type="radio"
            value="2nd Year"
            /> 2nd Year
            <input 
            v-model="yearLevel"
            type="radio"
            value="3rd Year"
            /> 3rd Year
            <input 
            v-model="yearLevel"
            type="radio"
            value="4th Year"
            /> 4th Year
            <br><br>

            <input 
            v-model="enrollmentConfirmed"
            type="checkbox"
            placeholder="Confirm enrollment"
            /> 
            
            <textarea
            v-model="reasonEnrollment"              
            placeholder="Reason for enrollment"
            ></textarea>
            <br><br>
            
            <button type="submit">Submit Student</button>
        </form>
    </template>