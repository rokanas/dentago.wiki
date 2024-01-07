# Schemas for the Dentago System

## Clinics
```js
const mongoose = require('mongoose');

const Schema = mongoose.Schema;

const clinicSchema = new Schema({
    id: {
        type: String,
        unique: true,
        required: true
    },
    name: {
        type: String,
        required: true
    },
    address: {
        type: String,
        required: true
    },
    location: {
        lat: {
            type: Number,
            required: true,
            validate: {
                validator: isValidLatitude,
                message: '{VALUE} is not a valid latitude'
            }
        },
        lng: {
            type: Number,
            required: true,
            validate: {
                validator: isValidLongitude,
                message: '{VALUE} is not a valid longitude'
            }
        }
    },
    hours: {
        type: [
            {
                type: Number,
                validate: {
                    validator: isValidHour,
                    message: '{VALUE} is not a valid hour'
                }
            }
        ],
        validate: {
            validator: isValidHoursArray,
            message: 'Invalid opening hours'
        },
        required: false,
        default: [8, 17]
    }
});

function isValidLatitude(value) {
    return value >= -90 && value <= 90;
}

function isValidLongitude(value) {
    return value >= -180 && value <= 180;
}

function isValidHour(value) {
    return value >= 0 && value <= 23;
}

function isValidHoursArray(value) {
    return Array.isArray(value) && value.length === 2 && value[1] > value[0];
}

module.exports = mongoose.model("Clinic", clinicSchema);
```

## Dentists

```js
const mongoose = require('mongoose');

const Schema = mongoose.Schema;

const dentistSchema = new Schema({
    id: {
        type: String,
        unique: true,
        required: true
    },
    name: {
        type: String,
        required: true
    },
    password: {
        type: String,
        required: true
    },
    clinic: {
        type: Schema.Types.ObjectId, ref: "Clinic"
    }
});

module.exports = mongoose.model("Dentist", dentistSchema);

```

## Patients
```js
const mongoose = require('mongoose');
const Schema = mongoose.Schema;

const patientSchema = new Schema({
    id: {
        type: String,
        unique: true,
        required: true
    },
    firstName: {
        type: String,
        required: true
    },
    lastName: {
        type: String,
        required: true
    },
    fullName: {
        type: String,
        // get fullName by concatenating first and last names
        get: function () {
            return `${this.firstName} ${this.lastName}`;
        },
        // set new fullName by splitting first and last names
        set: function (fullName) {
            const names = fullName.split(' ');
            this.firstName = names[0] || '';
            this.lastName = names[1] || '';
        }
    },
    password: {
        type: String,
        required: true
    },
    refreshToken: {
        type: String,
        unique: true
    }
});

module.exports = mongoose.model("Patient", patientSchema);
```

## Timeslots (appointments)
```js

const mongoose = require('mongoose');

const Schema = mongoose.Schema;

const timeslotSchema = new Schema({
    clinic: {
        type: Schema.Types.ObjectId,
        ref: "Clinic",
        required: true,
    },
    dentist: {
        type: Schema.Types.ObjectId,
        ref: "Dentist",
        required: false,
    },
    patient: {
        type: Schema.Types.ObjectId,
        ref: "Patient",
        required: false,
    },
    startTime: {
        type: Date,
        required: true,
    },
    endTime: {
        type: Date,
        required: true,
    },
});

module.exports = mongoose.model("Timeslot", timeslotSchema);


```