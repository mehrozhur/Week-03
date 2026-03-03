const winston = require('winston');

const logger = winston.createLogger({
  transports: [
    new winston.transports.Console(),
    new winston.transports.File({ filename: 'security.log' })
  ]
});

logger.info('Application started');

// Inside register route:
logger.info(`New user registered: ${email}`);
logger.warn(`Invalid email format attempted: ${email}`);

// Inside login route:
logger.info(`Successful login: ${email}`);
logger.warn(`Failed login - wrong password for: ${email}`);

// Inside profile route:
logger.info(`Profile accessed by: ${verified.email}`);
logger.warn('Unauthorized profile access attempt - no token');

Actual security.log Output:
{"level":"info","message":"Application started"}
{"level":"info","message":"Server started on port 3000"}
{"level":"info","message":"New user registered: test@gmail.com"}
{"level":"warn","message":"Failed login - wrong password for: test@gmail.com"}
