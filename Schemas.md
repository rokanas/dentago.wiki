# Schemas for the Dentago System

## Clinic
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

## Dentist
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

## Patient
```js
const mongoose = require('mongoose');
const Schema = mongoose.Schema;
const notificationSchema = require('./notification.js');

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
    },
    notifications: [{
        type: notificationSchema.schema, 
        ref: "Notification",
        default: [],
        required: false
    }],
    schedulePreferences: {
        type: preferenceSchema,
        default: null,
        required: false
    }
});

const preferenceSchema = new Schema({
    Monday: [{
        type: Number,
        min: 0,
        max: 23,
        unique: false,
        required: false,
        validate : {
            validator : Number.isInteger,
            message   : '{VALUE} is not an integer value'
          }
    }],
    Tuesday: [{
        type: Number,
        min: 0,
        max: 23,
        unique: false,
        required: false,
        validate : {
            validator : Number.isInteger,
            message   : '{VALUE} is not an integer value'
          }
    }],
    Wednesday: [{
        type: Number,
        min: 0,
        max: 23,
        unique: false,
        required: false,
        validate : {
            validator : Number.isInteger,
            message   : '{VALUE} is not an integer value'
          }
    }],
    Thursday: [{
        type: Number,
        min: 0,
        max: 23,
        unique: false,
        required: false,
        validate : {
            validator : Number.isInteger,
            message   : '{VALUE} is not an integer value'
          }
    }],
    Friday: [{
        type: Number,
        min: 0,
        max: 23,
        unique: false,
        required: false,
        validate : {
            validator : Number.isInteger,
            message   : '{VALUE} is not an integer value'
          }
    }],
    Saturday: [{
        type: Number,
        min: 0,
        max: 23,
        unique: false,
        required: false,
        validate : {
            validator : Number.isInteger,
            message   : '{VALUE} is not an integer value'
          }
    }],
    Sunday: [{
        type: Number,
        min: 0,
        max: 23,
        unique: false,
        required: false,
        validate : {
            validator : Number.isInteger,
            message   : '{VALUE} is not an integer value'
          }
    }]
});

module.exports = mongoose.model("Patient", patientSchema);

```

## Timeslot (appointment)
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
        validate: {
            validator: function (value) {
                // Check that date is after today's date
                return value > new Date();
            },
            message: 'Start time must be after today'
        }
    },
    endTime: {
        type: Date,
        required: true,
        validate: {
            validator: function(value) {
                // Check if endTime is after startTime
                return value > this.startTime;
            },
            message: 'End time must be after start time'
        }
    },
});

module.exports = mongoose.model("Timeslot", timeslotSchema);

```

## Notification
```js
const mongoose = require('mongoose');
const Schema = mongoose.Schema;

const notificationSchema = new Schema({
    category: {
        type: String,
        enum: ['CANCEL', 'RESCHEDULE', 'RECOMMENDATION'],
        required: true
    },
    message: {
        type: String,
        required: true
    },
    timeslots: [{
        type: Schema.Types.ObjectId, ref: "Timeslot",
        required: true
    }],
    read: {
        type: Boolean,
        default: false
    }

}, { timestamps: true }); // Timestamp for the notification

module.exports = mongoose.model("Notification", notificationSchema);

```

## LogCollection

```js
const mongoose = require('mongoose');
const Schema = mongoose.Schema;

// define schema for log subresource
const logSchema = new Schema({
    timeStamp: {
        type: String,
        required: true
    },
    topic: {
        type: String,
        required: true
    },
    service: {
        type: String,
        required: true
    },
    direction: {
        type: String,
        required: true
    },
    status: {
        type: String,
        required: true
    },
    reqId: {
        type: String,
        required: true
    }   
});

// define schema for log collection
const logCollectionSchema = new Schema({
    timeStamp: {
        type: String,
        required: true
    },
    logCollection: {
        type: [logSchema],
        required: true
    }
});

module.exports = mongoose.model("LogCollection", logCollectionSchema);

```
