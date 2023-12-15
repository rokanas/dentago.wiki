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
            required: true
        },
        lng: {
            type: Number,
            required: true
        }
    }
    // TODO: add opening hours
});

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