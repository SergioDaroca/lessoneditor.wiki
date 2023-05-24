# Fixing NESTBACKEND build


## 1. @nestjs/passport logOut needs an argument


Fixed the first error by adding a missing parameter to logOut.
See https://www.passportjs.org/concepts/authentication/logout/

```
apps/nestbackend/src/auth/auth.controller.ts

      req.logOut()
      req.logOut(
        function(err) {
          if (err) {
            return err;
          }
        }
      )
```

## 2. New sintax for typeOrm findOne & findOneBy:


```
apps/nestbackend/src/lesson/lesson.service.ts

-    const lesson = await this.lessonRepository.findOne(lessonId);
+    const lesson = await this.lessonRepository.findOneBy({lessonId: lessonId})

```

## 3. ShareLessonDTO interface seemed wrong, build contracts before building Nestbackend


This I'm not sure of, but went ahead for now:
The interface seems to be wrong since we are looking for userId which is a number, so I just changed it, and the errors disappeared, but **I'm not sure it was the correct thing to do. Also, I had to build the contracts project to ensure the correct interface was loadedwhen building nestbackend**:

```
libs/contracts/src/lib/lesson.dto.ts


export interface ShareLessonDTO {
-  invitationToUserId: string;
-  invitationByUserId: string;
+  invitationToUserId: number;
+  invitationByUserId: number;
}

```

## 4. findOne with relational arguments needs also a new sintax:


### apps/nestbackend/src/user/user.service.ts


```
apps/nestbackend/src/user/user.service.ts

-    const user = await this.userRepository.findOne(userId, { relations: ["lessons"] });
+    const user = await this.userRepository.findOne({
      where: {userId: userId},
      relations: ['lessons']
    });


    const lesson = await this.lessonRepository.findOne(lessonId, { relations: ["files"] });
    const lesson = await this.lessonRepository.findOne({
      where: {lessonId: lessonId},
      relations: ['files']
    });
```


### apps/nestbackend/src/lesson/lesson.service.ts


```
apps/nestbackend/src/lesson/lesson.service.ts


  async getLesson(lessonId: number): Promise<Lesson> {
-    const lesson = await this.lessonRepository.findOne(lessonId, { relations: ["files"] });
+    const lesson = await this.lessonRepository.findOne({
+      where: {lessonId: lessonId},
+      relations: ['files']
+    });

-    const invitedToUser = await this.userRepository.findOne(shareLesson.invitationToUserId, {relations: ["lessons"]});
+    const invitedToUser = await this.userRepository.findOne({
+      where: {userId: shareLesson.invitationToUserId},
+      relations: ['lessons']
+    });
    
```

## All errors are fixed.

Must check if the changed interface gives trouble. And remember to build contracts first.